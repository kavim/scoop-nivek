# scoop-bucket

Bucket do [Scoop](https://scoop.sh) com os programas da Nivek Code.

## Nivek Read

Editor leve e escuro de texto e Markdown para Windows: https://nivekcode.com/read

~~~powershell
scoop bucket add thenivekcode https://github.com/thenivekcode/scoop-bucket
scoop install thenivekcode/nivek-read
~~~

Para atualizar: `scoop update nivek-read`. Para remover: `scoop uninstall nivek-read`.

O Scoop baixa o instalador direto de products.nivekcode.com, confere o SHA-256 e extrai os arquivos. Ele não passa pelo navegador, então o bloqueio de download do Chrome não acontece.

Observação: o Scoop extrai o instalador em vez de executá-lo. Por isso, a instalação pelo Scoop não registra o Nivek Read em "Abrir com" do Explorador. O atalho "Nivek Read" fica em Menu Iniciar > Scoop Apps, e o comando `nivek-read arquivo.md` funciona no terminal.

## Nova versão

No repositório do Nivek Read, rode `packaging\bump.ps1 -Version X.Y.Z -InstallerPath dist-release\NivekRead-X.Y.Z-setup.exe -CheckPublished` depois de publicar o instalador e o latest.json. Depois faça commit aqui.
