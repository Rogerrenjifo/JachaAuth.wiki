Welcome to the JachaAuth wiki!

git_branch(){
    git branch  2>/dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/(\1)/'
}

export LS_COLORS='di=34:ln=35:so=32:pi=33:ex=31:bd=31:cd=31:su=31:sg=46:tw=32:ow=32'
export PS1='\[\033[1;36m\]\u@\h:\[\033[0m\]\[\033[1;32m\]\w\[\033[1;35m\]$(__git_ps1 " (%s)")\[\033[1;37m\]\$ '

