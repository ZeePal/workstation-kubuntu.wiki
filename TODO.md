* add: https://rtyley.github.io/bfg-repo-cleaner/
* add: https://github.com/trufflesecurity/trufflehog
* add: trufflehog to git pre-commit hook like awslabs/git-secrets
* add: `go install mvdan.cc/sh/v3/cmd/shfmt@latest`
* create: cli to update all non-apt software (include easy opt-in update scripts)
* look into: https://github.com/eth-p/bat-extras#scripts
* look into: https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html#install-plugin-verify
* look into: https://github.com/awslabs/awscli-aliases
* look into: ventoy
* enable Docker BuildKit by default: /etc/docker/daemon.json - `{"features":{"buildkit":true}}`
* add `force_display = true` for `~/.config/starship.toml` under `[aws]`
* `git config --global init.defaultBranch main`
* add `s3 =\n    signature_version = s3v4` to `get_aws_sso_profiles`
* add `apt install most`
* add `pip install ipython`
* add `~/.ipython/profile_default/startup/imports.py` (boto3, requests, re, etc)
* investigate using https://github.com/rcaloras/bash-preexec to save the command before executing it
* update alias `tp` with `-out plan.tfplan`
* investigate into `gcloud beta terraform vet`
* investigate bug in `get_aws_sso_profiles` for multiple alias's to same account
* add alias/function for: ``
* move `$time` to first entry of `~/.config/starship.toml:format`
* add to `~/.config/starship.toml`:
```
[time]
disabled = false
format = "[$time]($style) "
time_format = "%H:%M"
```
* add to `~/.gitconfig`:
```
[push]
	autoSetupRemote = true
```
* investigate/add: https://docs.commonfate.io/granted/getting-started#installing-the-cli

# Add Alias's
```shell
alias man="PAGER=most man"
alias srm='shred -f -u -v -z --random-source=<(openssl enc -aes-128-ctr -pbkdf2 -nosalt -pass "pass:$(dd if=/dev/urandom bs=128 count=1 status=none |base64 -w 0)" </dev/zero)'
alias gssh='gcloud compute ssh --tunnel-through-iap'
alias glogin='gcloud auth login --update-adc'

alias gfa="git pull --ff-only --all"
alias gco="git checkout"
alias gcom='git checkout "$(remote_default="$(git branch -lr origin/HEAD)";remote_default="${remote_default##*/}";echo "${remote_default:-main}")"'
alias gcon="git checkout -b"
alias gfm="gcom && gf"

alias taa="terraform apply -parallelism=1000"
alias tpa="terraform apply -parallelism=1000 plan.tfplan"
alias trm="rm -rf .terraform/ .terraform.lock.hcl"

alias ?='openssl enc -aes-128-ctr -pbkdf2 -nosalt -pass "pass:$(dd if=/dev/urandom bs=128 count=1 status=none |base64 -w 0)" </dev/zero'

function mvd {
    for file in "$@"; do
        local enabled_name="${file%.DISABLED}"
        local disabled_name="${enabled_name}.DISABLED"

        if [ -e "$enabled_name" ]; then
            mv --no-clobber --verbose "$enabled_name" "$disabled_name"
        elif [ -e "$disabled_name" ]; then
            mv --no-clobber --verbose "$disabled_name" "$enabled_name"
        else
            echo "WARNING: Unable to locate '$enabled_name' or '$disabled_name'" >&2
        fi
    done
}
```

# Add NeoVim Plugins
- https://github.com/Afourcat/treesitter-terraform-doc.nvim