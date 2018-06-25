#### ZSH e Oh-My-ZSH:

1. **Instalando o ZSH:**
   - No Manjaro, abra o terminal e digite

     ```bash
     sudo pacman -S zsh
     ```

     - Ou abra o Pamac ou o Octopi, busque por "zsh" e instale.

   - Substitua o bash pelo ZSH digitando:
     ```bash
     sudo chsh -s /usr/bin/zsh
     ```

   - Em seguida, teste se funcionou usando:

     ```bash
     echo \$SHELL
     ```
   - Se funcionou, reinicie o sistema.

2. **Instalando o oh-my-zsh:**

   - Vá até https://github.com/robbyrussell/oh-my-zsh

   - Instale o oh-my-zsh via curl ou wget:

     - Abra o terminal e digite: 

       ```bash 
       sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
       ```

   2.1 **Temas do ZShell:**

   - Vá até https://github.com/robbyrussell/oh-my-zsh/wiki/themes
   - Escolha um tema e então copie seu nome
   - Vá até o .zshrc, procure por "ZSH_THEME" e substitua "robbyrussell" pelo nome do tema escolhido
   - Reinicie seu shell

3. **Instalando o Powerline**

  - Vá até https://github.com/powerline/powerline
  - Vá também até https://powerline.readthedocs.io/en/latest/installation.html
    - Cheque se você tem o pip instalado digitando "pip" no terminal
      - Se não tiver, 
        - vá até https://pip.pypa.io/en/stable/installing/
        - digite curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py no terminal
        - digite no terminal:
          ```bash
          sudo python get-pip.py
          ```
        
        - Cheque a instalação
  - Digite no terminal
    ```bash
    sudo pip install powerline-status
    ```
    3.1 **Instalando uma fonte própria para o Powerline**

    - Vá até https://github.com/powerline/fonts

    - Baixe o repositório

    - Copie a pasta "*Inconsolata*" para o diretório */usr/share/fonts*

    - Selecione "*Inconsolata for Powerline*" nas configurações do seu terminal

    - Se estiver usando o *urxvt*, atualize o *.XResources* usando

      ```bash
      xrdb ~/.Xresources
      ```

4. **Instalando e configurando o Powerlevel9k**
   - Vá até https://github.com/bhilburn/powerlevel9k/wiki/Install-Instructions#option-2-install-for-oh-my-zsh
   - Clone o repositório usando: 
     - $ git clone https://github.com/bhilburn/powerlevel9k.git ~/.oh-my-zsh/custom/themes/powerlevel9k
   - Insira "powerlevel9k/powerlevel9k" no lugar do seu tema atual no seu .zshrc
5. **Instalar o zsh-autosuggestions**
   - Vá até https://github.com/zsh-users/zsh-autosuggestions/blob/master/INSTALL.md
   - Escolha o método de instalação mais adequado