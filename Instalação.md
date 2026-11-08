# Instalação

## Requisitos

- Windows 10 ou 11 (o programa usa o .NET Framework 4.8, que já vem no Windows).
- **Microsoft Edge** ou **Google Chrome** instalado. Eles são usados, de forma invisível, para exportar e importar os arquivos `.PJC`.
- Pelo menos uma versão do **PJe-Calc Cidadão** instalada (testado na 2.14.0 e na 2.16.0).

## Download

Na página **[Releases](https://github.com/lfeliipeadv-stack/pjecalc-backup/releases/latest)**:

| Arquivo | Para quê |
|---|---|
| `PJeCalcBackup.exe` | O programa com janela. Já traz dentro a [[Versão para o CMD]]. É o recomendado. |
| `PJeCalcBackup-vX.Y.Z.zip` | Os mesmos arquivos separados: o programa, a versão para o CMD e o `backup-calculos.bat`. |
| `SHA256.txt` | Os códigos para conferir que o arquivo baixado é exatamente o publicado. |

## O aviso "O Windows protegeu o computador"

Na primeira vez, o Windows pode mostrar esse aviso azul. Ele aparece porque o programa não tem assinatura digital, que é paga, e não porque ele seja perigoso.

Clique em **Mais informações → Executar assim mesmo**.

Os arquivos são compilados automaticamente pelo GitHub a partir do código-fonte público, e o SHA-256 de cada um aparece na página da versão.

## Instalar com um clique

Ao abrir o `PJeCalcBackup.exe` direto da pasta de Downloads, aparece no topo a faixa **"Instalar"**. Ela:

- copia o programa para `%LOCALAPPDATA%\Programs\PJe-Calc Backup`, sem pedir senha de administrador;
- cria atalhos na **Área de Trabalho** e no **menu Iniciar**, sem duplicar um que já exista;
- registra o programa em **Configurações do Windows → Aplicativos instalados**;
- instala junto a versão para o CMD e o `backup-calculos.bat`.

Também dá para usar sem instalar. Nesse caso, feche a faixa no **✕**.

> Instale se for usar o [[Backup automático]]: assim ele continua funcionando mesmo que o arquivo baixado seja apagado.

## Atualizar

Ao abrir, o programa verifica no GitHub se há uma versão nova. Ele só consulta a página do projeto; nenhum dado seu é enviado. Quando há, aparece a faixa **"Nova versão disponível"**:

- **Atualizar agora**: baixa a versão nova, confere o SHA-256 de cada arquivo e reinicia o programa. Se algum arquivo não conferir, nada é alterado.
- **O que mudou**: abre a página da versão nova.

A verificação pode ser desligada em [[Configurações]]. Pelo CMD: `PJeCalcBackup-Console.exe --atualizar`.

## Desinstalar

- Pelo Windows: **Configurações → Aplicativos → Aplicativos instalados → PJe-Calc Backup → Desinstalar**; ou
- pelo programa: **⚙ → Atualizações → Desinstalar…**

São removidos o programa, os atalhos e o backup automático. **Seus backups e o PJe-Calc não são alterados.**
