# Установка Neovim в Linux

Это руководство охватывает основные способы установки Neovim на дистрибутивы Linux.

## Установка из официальных репозиториев (рекомендуется)

Перед установкой обновите индекс пакетов вашего дистрибутива.

### Для дистрибутивов на основе Debian/Ubuntu
```bash
sudo apt update
sudo apt install neovim
```

### Для дистрибутивов на основе Fedora/RHEL
```bash
sudo dnf install neovim
```

### Для дистрибутивов на основе Arch Linux
```bash
sudo pacman -S neovim
```

### Для openSUSE
```bash
sudo zypper install neovim
```

## Установка с помощью менеджера пакетов AppImage
AppImage — это переносимый формат пакетов, который не требует установки.  
1. Скачайте последнюю версию Neovim с [официальной страницы релизов на GitHub](https://github.com/neovim/neovim/releases).  
2. Сделайте файл исполняемым:
```bash
chmod u+x nvim.appimage
```
3. Запустите Neovim:
```bash
./nvim.appimage
```

## Установка с помощью менеджера пакетов Snap
```bash
sudo snap install nvim --classic
```

## Установка из исходного кода
Этот способ подходит для тех, кому нужна самая свежая версия.  
1. Убедитесь, что установлены все зависимости:  
**Для Debian/Ubuntu:**
```bash
sudo apt install ninja-build gettext cmake unzip curl build-essential
```
2. Клонируйте репозиторий Neovim:
```bash
git clone https://github.com/neovim/neovim
cd neovim
```
3. Соберите и установите проект:
```bash
make CMAKE_BUILD_TYPE=Release
sudo make install
```

## Проверка установки
После завершения установки проверьте версию Neovim, чтобы убедиться, что всё прошло успешно:
```bash
nvim --version
```

