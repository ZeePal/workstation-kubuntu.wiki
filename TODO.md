* race condition: cargo role requires cmake installed via apt

* add draw.io
* investigate [stow](https://linux.die.net/man/8/stow)
  * idea: [.dotfiles](https://github.com/ThePrimeagen/.dotfiles/blob/master/install)
* add: https://rtyley.github.io/bfg-repo-cleaner/
* investigate/add pre-commit: https://github.com/Yelp/detect-secrets
* investigate/add pre-commit: https://github.com/gitleaks/gitleaks
* investigate/add pre-commit: https://github.com/thoughtworks/talisma
* create: cli to update all non-apt software (include easy opt-in update scripts)
* look into: https://github.com/eth-p/bat-extras#scripts
* look into: https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html#install-plugin-verify
* look into: https://github.com/awslabs/awscli-aliases
* look into: ventoy
* add `pip install ipython`
* add `~/.ipython/profile_default/startup/imports.py` (boto3, requests, re, etc)
* add `.venv` to `~/.config/git/ignore`
* add `isort` to `pipx install`
* update alacritty from `[shell] program = "tmux"` to `[terminal.shell] program = "tmux"`
* bump ripgreps `--max-columns` to 250
* add apt install datamash gnuplot

# Add Alias's
```shell
function gcd {
	local g="/home/$USER/git"
	if [ ! -e "$g/$1" ]; then
		(cd "$g" && gclone "$1")
	fi
	cd "$g/$1"
}
alias plot='gnuplot -e "set terminal dumb 120,50; set output \"/dev/stdout\"; plot \"/dev/stdin\" notitle"'
```


# Add NeoVim Plugins
- https://github.com/nvim-neo-tree/neo-tree.nvim
- https://github.com/Afourcat/treesitter-terraform-doc.nvim