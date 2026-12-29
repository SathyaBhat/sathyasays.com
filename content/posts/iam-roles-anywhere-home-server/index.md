+++
title = "No More Access Keys on My Home Server: Using IAM Roles Anywhere with Bedrock"
author = "Sathyajith Bhat"
type = "post"
date = 2026-12-29
url = "/iam-roles-anywhere-home-server/"
summary = "How I use IAM Roles Anywhere and a small offline CA to give my home server and desktop short-lived AWS credentials for Bedrock, with no access keys on disk."
categories = ["AWS"]
tags = ["aws", "iam", "roles-anywhere", "bedrock", "self-hosting", "docker", "dokploy"]
draft = true
+++

I've been building [poe-agent](https://github.com/SathyaBhat/poe-agent), a Path of Exile 2 assistant that runs partly on my Windows desktop and partly on my home server, wraeclast. Both halves call Claude models on Amazon Bedrock, which means both machines need AWS credentials.

The easy way is to create an IAM user, generate an access key and drop it in `~/.aws/credentials` or a `.env` file. I've done that plenty of times, and I didn't want to do it again. An access key doesn't expire, it sits in plain text on a machine that's on my home network, and if it leaks, it works from anywhere until I notice and revoke it.

EC2 instances and Lambda functions get short-lived credentials from their IAM role. [IAM Roles Anywhere](https://docs.aws.amazon.com/rolesanywhere/latest/userguide/introduction.html) gives machines outside AWS the same thing, in exchange for an X.509 certificate.

### How it works

There are four parts:

- **A trust anchor**, which is the CA certificate you tell AWS to trust. It can be AWS Private CA, or your own CA certificate. I used my own.
- **A profile**, which lists the roles that can be assumed through Roles Anywhere and how long sessions last.
- **The role's trust policy**, which says the role trusts `rolesanywhere.amazonaws.com`, and under which conditions.
- **[`aws_signing_helper`](https://docs.aws.amazon.com/rolesanywhere/latest/userguide/credential-helper.html)**, a small binary from AWS. It signs a request with the host's private key, sends it along with the certificate, and gets back temporary STS credentials.

The AWS CLI and SDKs don't need to know any of this. The signing helper plugs in through `credential_process` in `~/.aws/config`, so anything that reads a named profile just works. In my case the credentials last an hour, after which the SDK runs the helper again.

### A small offline CA

AWS Private CA costs USD 400 a month for a general-purpose CA, which is a lot for two machines. Instead, I wrote [`pki.py`](https://github.com/SathyaBhat/poe-agent/blob/main/infra/aws/pki.py), about 150 lines of Python on top of the `cryptography` package. It has three subcommands:

```bash
# On the desktop, once: create the CA key (EC P-384) and certificate
python pki.py init-ca --dir ~/.poe-agent/pki/ca

# On each host: create the host key (EC P-256) and a CSR
python pki.py host-key --dir ~/.poe-agent/pki --cn poe-agent-wraeclast

# Back on the desktop: sign the CSR as a client certificate
python pki.py sign --ca-dir ~/.poe-agent/pki/ca --csr poe-agent-wraeclast.csr --out poe-agent-wraeclast.pem
```

The split matters. Each host generates its own private key, and only the CSR and the signed certificate move between machines, so a host key never leaves its host. The CA key stays on the desktop, readable only by my user. Keys are written with mode 0600, and the script refuses to overwrite an existing one.

The host certificates have the `clientAuth` extended key usage, which is what Roles Anywhere expects, and are valid for a year.

### One role per host

Each host gets its own role, `poe-agent-desktop` and `poe-agent-wraeclast`, and each role only trusts certificates with the matching common name (CN):

```json
{
  "Effect": "Allow",
  "Principal": { "Service": "rolesanywhere.amazonaws.com" },
  "Action": ["sts:AssumeRole", "sts:TagSession", "sts:SetSourceIdentity"],
  "Condition": {
    "StringEquals": { "aws:PrincipalTag/x509Subject/CN": "poe-agent-wraeclast" },
    "ArnEquals": {
      "aws:SourceArn": "arn:aws:rolesanywhere:ap-southeast-2:123456789012:trust-anchor/<trust-anchor-id>"
    }
  }
}
```

Roles Anywhere turns the certificate's subject fields into session tags, so `x509Subject/CN` is the CN from the certificate. Without that condition, any certificate my CA signs could assume any role in the profile. The `aws:SourceArn` condition pins the role to my trust anchor, so a certificate from some other trust anchor in the account can't use it either.

The permission policy is just as narrow. It allows `bedrock:InvokeModel` and `bedrock:InvokeModelWithResponseStream` on two inference profiles, the `au.` Sonnet 5.5 and Haiku 5.5 ones in ap-southeast-2. Cross-region inference profiles route requests to the foundation model in more than one region, so the policy also has to allow the foundation models themselves, but only when the call comes through those profiles:

```json
{
  "Effect": "Allow",
  "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
  "Resource": [
    "arn:aws:bedrock:ap-southeast-2::foundation-model/anthropic.claude-sonnet-5-5",
    "arn:aws:bedrock:ap-southeast-4::foundation-model/anthropic.claude-sonnet-5-5"
  ],
  "Condition": {
    "StringEquals": {
      "bedrock:InferenceProfileArn": "arn:aws:bedrock:ap-southeast-2:123456789012:inference-profile/au.anthropic.claude-sonnet-5-5"
    }
  }
}
```

(The real policy lists Haiku as well. I've cut it here to keep the example short.)

A [`setup.sh`](https://github.com/SathyaBhat/poe-agent/blob/main/infra/aws/setup.sh) script creates the trust anchor, the roles, the profile and a budget. It's idempotent, so I can run it again after changing a policy.

### The AWS config profile

On wraeclast, the profile in `~/.aws/config` looks like this:

```ini
[profile poe-agent]
region = ap-southeast-2
credential_process = /home/sathyabhat/.poe-agent/bin/aws_signing_helper credential-process
    --certificate /home/sathyabhat/.poe-agent/pki/poe-agent-wraeclast.pem
    --private-key /home/sathyabhat/.poe-agent/pki/poe-agent-wraeclast.key
    --trust-anchor-arn arn:aws:rolesanywhere:ap-southeast-2:123456789012:trust-anchor/<trust-anchor-id>
    --profile-arn arn:aws:rolesanywhere:ap-southeast-2:123456789012:profile/<profile-id>
    --role-arn arn:aws:iam::123456789012:role/poe-agent-wraeclast
```

I've wrapped the line for readability, but in the real file `credential_process` has to be on one line. I also checked the helper binary's SHA-256 against the one AWS publishes before using it, since it's going to handle the private key.

### Using it from Docker on Dokploy

The poe-agent server runs on wraeclast as a Docker Compose app deployed by [Dokploy](https://dokploy.com/). The container needs the same credentials, without copying the key into the image. The relevant part of the compose file:

```yaml
server:
  environment:
    AWS_CONFIG_FILE: /aws/config
    AWS_SHARED_CREDENTIALS_FILE: /dev/null
  user: ${POE_AGENT_USER}
  volumes:
    - ${POE_AGENT_DIR}:/poe-agent:ro
    - ${POE_AGENT_AWS_CONFIG}:/aws/config:ro
```

`POE_AGENT_DIR` holds the signing helper, the certificate and the key, mounted read-only. The mounted AWS config is a copy of the profile above, with paths under `/poe-agent` instead of my home directory. Setting `AWS_SHARED_CREDENTIALS_FILE` to `/dev/null` makes sure the SDK can't pick up a stray credentials file.

The key file is mode 0600, so the container has to run as the user that owns it. `POE_AGENT_USER` is that user's `uid:gid`. I preferred this to loosening the key's permissions.

### Checking it works

Getting a call to succeed is only half the test. I also wanted to see the denials, so I checked from each host that:

- The `au.` Sonnet 5.5 and Haiku 5.5 inference profiles answer.
- The `global.` Sonnet 5.5 profile and the `au.` Sonnet 4.6 profile get `AccessDeniedException`.
- The desktop's certificate can't assume the wraeclast role. That's the CN condition doing its job.

`aws sts get-caller-identity --profile poe-agent` is also a quick way to see which role you're actually using.

### Gotchas

**A Bedrock API key wins over the profile.** If `AWS_BEARER_TOKEN_BEDROCK` is set, the SDK uses it for Bedrock calls and ignores the role. I used one for early tests, so I make sure it's unset wherever poe-agent runs. Otherwise none of the policy above applies.

**`credential_process` opens a console window on Windows.** The desktop app is a GUI app, and the Rust AWS SDK runs `credential_process` through `cmd.exe` without the flag that hides the window. The first chat message after startup flashed a console window. The fix was to run the signing helper from my own credential provider with `CREATE_NO_WINDOW` set.

**Certificates expire.** My host certificates expire on 2027-12-13, and nothing renews them for me. Renewal means a new CSR on each host and another `pki.py sign`. When they lapse, poe-agent will just start failing with credential errors, so it's worth setting a reminder.

**Least privilege doesn't cap spend.** A role that can only call two models can still call them a lot. `setup.sh` also creates a USD 20 monthly budget that emails me at 80% of actual spend and when the forecast goes over 100%.

### Wrapping up

Roles Anywhere has no charge of its own, and after the initial setup there's nothing to run day to day. Nothing on either machine can be copied and used for more than an hour, and what it can be used for is two models in one region.

I've since used the same setup for something unrelated. The Terraform that manages the CDN for my other blog runs from wraeclast with a `cdn-terraform-wraeclast` role in a different AWS account. That account has its own trust anchor in us-east-1, which trusts the same offline CA, so it was a new CSR, a `pki.py sign` and one more profile in `~/.aws/config`.
