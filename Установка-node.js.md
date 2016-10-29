Для автоматизации сборки макетов при верстке крупных проектов может потребоваться использование **npm** и **node.js**.    
**node.js** - платформа, позволяющая выполнять **JavaScript** не только в браузере.    
**npm** - менеджер пакетов, устанавливается автоматически при установке **node.js**    

_Прежде, чем устанавливать, необходимо убедиться в том, что у вас уже не установлены данные приложения_    
если установлено    
```
node -v
> v4.5.0
npm -v
> 2.15.9
```
_следовательно далее по этой инструкции ничего не нужно делать_    

_Если вывод выше указанных комманд примерно такой_    
```
> bash: node: command not found
```
_то node.js не установлен и инструкция ниже имеет смысл_    

## :desktop_computer: Ubuntu
В терминале выполняем 2 комманды:
```
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs
```

## :desktop_computer: Mac OS X
В терминале выполняем комманду:
```
curl "https://nodejs.org/dist/latest/node-${VERSION:-$(wget \
-qO- https://nodejs.org/dist/latest/ | sed -nE \
's|.*>node-(.*)\.pkg</a>.*|\1|p')}.pkg" > \
"$HOME/Downloads/node-latest.pkg" && sudo installer \
-store -pkg "$HOME/Downloads/node-latest.pkg" -target "/"
```
или
```
brew install node
```

## :desktop_computer: Windows
Скачиваем Windows Installer по ссылке https://nodejs.org/en/download/ и запускаем его.