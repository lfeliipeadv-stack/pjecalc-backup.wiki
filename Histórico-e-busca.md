# Histórico e busca

<img src="https://raw.githubusercontent.com/lfeliipeadv-stack/pjecalc-backup/main/docs/tela-historico.png" alt="Histórico" width="640">

## Histórico

A aba **Histórico** lista os backups, as restaurações e as migrações feitos na pasta de backups, do mais recente para o mais antigo. Cada item mostra a data, as versões, a quantidade de cálculos, a conferência e se o banco foi copiado.

Os botões de cada item:

- **Abrir pasta**: abre a pasta da operação.
- **Restaurar .PJC**: abre a [[restauração|Restaurar]] já com os arquivos daquele backup.
- **Restaurar banco**: abre a restauração do banco completo daquele backup.

Backups feitos pelas versões antigas do programa também aparecem.

## Buscar um cálculo nos backups

A caixa de busca (Ctrl+F) procura **dentro de todos os backups**:

- pelo nome do **reclamante** ou do **reclamado**;
- pelo **número do processo**, inteiro ou só parte dele.

O resultado mostra em quais backups aquele cálculo está, do mais recente para o mais antigo. Cada resultado tem:

- **Mostrar arquivo**: abre a pasta com o arquivo selecionado;
- **Restaurar**: restaura **só aquele cálculo**.

Na primeira busca, o programa lê os `.PJC` da pasta de backups e guarda um índice. As buscas seguintes são instantâneas.

## Limpar backups antigos

O botão **Limpar antigos…** aplica a regra de limpeza escolhida em [[Configurações]] e mostra antes quais backups sairiam. Eles vão para a **Lixeira** do Windows, de onde dá para recuperar.
