
> [!NOTE] Descrição
> Aqui ficará todos os problemas que enfrentei e suas soluções. o layout de cada problema será dividido em tres partes: 
> - Tema
> - Descrição (Podendo conter imagens)
> - Solução

## PATH - vscode não encontrando o GCC

Após a instalação do compilador GCC, o VsCode não conseguia encontra-lo, a forma que descobri isso foi pelo erro do próprio VsCode dizendo que não podia localizar. 

Imagem de exemplo:
![[Erro PATH.png]]

Solução:
Foi necessário adicionar o local bin do compilador no PATH padrão de busca do Windows, pois, por padrão o Windows não procura em todos os locais um exe chamado 'gcc' e sim utiliza a sua lista de diretórios padrão que fica em Variáveis de Ambiente do Windows.
![[Variaveis de Ambiente.png]]


# Proximo problema
