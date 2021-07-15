# Arch Linux

## Instalação
Como instalar: [INSTALL.md](https://github.com/vibraniumdev/dotfiles/wiki/Instala%C3%A7%C3%A3o) (em construção).
Clone este repositório para a pasta `~/.dotfiles`: 

`mkdir ~/.dotfiles && git clone git@github.com:vibraniumdev/dotfiles.git ~/.dotfiles`

rm ~/.config/nvim/init.vim && ln -s ~/.dotfiles/init.vim ~/.config/nvim

mkdir ~/.config/nvim/config && ln -s ~/.dotfiles/nvim-config/* ~/.config/nvim/config

brew install pyenv (Mac) (qual o passo a passo pro Linux?)

rm ~/.zshrc && ln -s ~/.dotfiles/.zshrc ~/

ln -s ~/.dotfiles/.alias ~/

sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k

echo 'source ~/.oh-my-zsh/custom/themes/powerlevel10k/powerlevel10k.zsh-theme' >>~/.zshrc

Colocar o "export ZSH" dependente de sistema operacional (ou usar sempre o mesmo nome de usuário?). Isso, exportar o caminho do Zsh (diferenca eh /Users ou /home)

git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting

* Dar um `chmod +x` no script da polybar

* Instalar a fonte vim-devicons para habilitar os ícones na NERDTree

* Criar o alias `gotopolybar='vim $HOME/.config/polybar/config'`
