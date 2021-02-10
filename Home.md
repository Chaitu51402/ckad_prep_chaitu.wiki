Welcome to the ckad_prep_chaitu wiki!


Enabling Auto fill

1) apt install bash-completion
2) source /usr/share/bash-completion/bash_completion
3) echo 'source <(kubectl completion bash)' >>~/.bashrc
4) kubectl completion bash >/etc/bash_completion.d/kubectl
5) alias kg= 'kubectl get'
6) complete -F __start_kubectl kg
7) echo 'alias kgp="kubectl get pods " ' >>~/.bashrc
8) echo 'complete -F __start_kubectl kgp' >>~/.bashrc
9) source ~/.bashrc
10) export do="--dry-run=client -o yaml"
11) export kill="--grace-period=0 --force"
12) echo "alias kn='k config set-context --current --namespace '" >> ~/.bashrc

13) kubectl config set-context...

14)set tabstop=2

15)set shiftwidth=2

16) set expandtab

17) set number

18) set cursorline

19) set autoindent


20) kubectl explain pods --recursive | grep envFrom -A3




