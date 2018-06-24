## 1: ZSH e Oh-My-ZSH:

### 1.1: Instalando o ZSH:

​	No Manjaro/Arch, abra o terminal e digite:

- \# pacman -S zsh

#### 1.1.1: Ativando o autosuggestions:
- \$ pacman -S zsh-autosuggestions

### 1.2: Configurando o ZSH como padrão (no lugar do Bash):

No terminal, digite:

- $ chsh -s \$(which zsh)

Em seguida, teste se funcionou usando:

- echo \$SHELL

