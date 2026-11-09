# Histórico e busca

## Histórico

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/historico.png" alt="Aba Histórico" width="760">

A aba **Histórico** lista tudo o que foi feito na pasta de backups, do mais recente para o mais antigo:

| Tipo | O que é |
|---|---|
| **Backup** | Um backup feito pela tela, pelo CMD ou pelo [[Backup automático]] |
| **Migração entre versões** | Uma [migração](Migrar-entre-versões), com a cópia do banco de destino |
| **Restauração de .PJC** / **Restauração do banco** | A cópia de segurança feita antes de uma [restauração](Restaurar) |
| **Mudança na numeração** | A cópia do banco feita pela aba [Numeração](Numeração-dos-cálculos) antes de mudar a numeração |

Cada item mostra a data e a hora, as versões, a quantidade de cálculos, quantos foram conferidos, se o banco foi copiado e a pasta. A bolinha fica verde quando a operação terminou sem falhas e amarela quando houve alguma (a quantidade aparece no texto, por exemplo "1 falha(s)").

Os botões de cada item:

- **Abrir pasta**: abre a pasta no Explorador.
- **Restaurar .PJC**: abre a aba [[Restaurar]] já com os arquivos daquele backup.
- **Restaurar banco**: abre a restauração do banco completo daquele backup. Nas cópias "antes da restauração", nas migrações e nas mudanças de numeração, é o jeito de **desfazer**.

**Atualizar** relê a pasta. Backups feitos por versões antigas do programa também aparecem.

## Buscar um cálculo dentro dos backups

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/historico-busca.png" alt="Busca de um cálculo nos backups" width="760">

A caixa de busca (Ctrl+F) procura **dentro de todos os backups**:

- pelo nome do **reclamante** ou do **reclamado**, inteiro ou só parte dele;
- pelo **número do processo**, inteiro ou só parte dele.

O resultado diz quantos arquivos foram achados e de quantos cálculos diferentes, e lista do backup mais recente para o mais antigo. Assim dá para pegar a versão de um cálculo de antes de uma alteração.

Cada resultado tem:

- **Mostrar arquivo**: abre a pasta com o arquivo já selecionado;
- **Restaurar**: abre a aba [[Restaurar]] com **só aquele cálculo**.

Na primeira busca, o programa lê os `.PJC` da pasta de backups e guarda um índice. As buscas seguintes são instantâneas. **Esc** limpa a busca.

## Limpar backups antigos

O botão **Limpar antigos…** aplica a regra de limpeza escolhida em [[Configurações]] (por exemplo, "Manter só os últimos 5 backups") e mostra antes o que sairia:

<img src="https://raw.githubusercontent.com/wiki/lfeliipeadv-stack/pjecalc-backup/images/historico-limpeza.png" alt="Confirmação da limpeza de backups antigos" width="520">

- Os backups vão para a **Lixeira** do Windows, de onde dá para recuperar.
- O backup mais recente sem falhas **nunca** é apagado.
- As cópias de segurança de restaurações, migrações e mudanças de numeração **não entram** na limpeza.
- Em pendrive ou pasta de rede, onde não há Lixeira, o programa avisa que os backups seriam apagados de vez.
