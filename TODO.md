* add: https://rtyley.github.io/bfg-repo-cleaner/
* add: https://github.com/trufflesecurity/trufflehog
* add: trufflehog to git pre-commit hook like awslabs/git-secrets
* create: cli to update all non-apt software (include easy opt-in update scripts)
* look into: https://github.com/eth-p/bat-extras#scripts
* look into: https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html#install-plugin-verify
* look into: https://github.com/awslabs/awscli-aliases
* look into: ventoy
* enable Docker BuildKit by default: /etc/docker/daemon.json - `{"features":{"buildkit":true}}`
* add `s3 =\n    signature_version = s3v4` to `get_aws_sso_profiles`
* add `pip install ipython`
* add `~/.ipython/profile_default/startup/imports.py` (boto3, requests, re, etc)
* investigate using https://github.com/rcaloras/bash-preexec to save the command before executing it
* investigate into `gcloud beta terraform vet`
* investigate bug in `get_aws_sso_profiles` for multiple alias's to same account

# Add Alias's
```shell
alias ?='openssl enc -aes-128-ctr -pbkdf2 -nosalt -pass "pass:$(dd if=/dev/urandom bs=128 count=1 status=none |base64 -w 0)" </dev/zero'
```

# Add NeoVim Plugins
- https://github.com/Afourcat/treesitter-terraform-doc.nvim