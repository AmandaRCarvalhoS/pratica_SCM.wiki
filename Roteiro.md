
R001. Implementar o método que escreve o prompt de linha de comando do shell, que indica qual o usuário está utilizando e qual o diretório de trabalho atual. O prompt do shell é da forma “login#UID:workdir>”. Como exemplo, se tiver um usuário cujo UID é 1337, nome de login é “alunos2012”, e o diretório atual de trabalho do processo do shell é “/home/shared/”, o prompt será da seguinte forma: alunos2012#1337:/home/shared/%

R002. O método lerComando() é responsável por ler o comando digitado pelo usuário e criar uma instância da classe ComandoPrompt, que será utilizada adiante pelo programa do shell para interpretar e executar o comando.

R003. O método executarComando() recebe o comando lido e seus parâmetros para realizar uma ação, desde que o comando seja entendido e suportado. A lista de comandos suportados é a seguinte:

  R003-a. encerrar: termina o programa retornando 0 (significa que terminou com sucesso, sem erros);

  R003-b. relogio: exibe a data e a hora atual do sistema. Implementar esta ação no método exibirRelogio();

  R003-c. la: lista os nomes de todos os arquivos e diretórios do atual diretório de trabalho, um em cada linha. Implementar esta ação no método escreverListaArquivos().

  R003-d. cd: cria um novo diretório com nome definido pelo primeiro argumento em ComandoPrompt::getArgumentos. Este diretório é colocado no diretório atual de trabalho. Implementar esta ação no método criarNovoDiretorio;

  R003-e. ad: apaga o diretório especificado pelo primeiro argumento em ComandoPrompt::getArgumentos. Implementar esta ação no método apagarDiretorio;

  R003-f. mdt: troca o atual diretório de trabalho pelo especificado pelo primeiro argumento em ComandoPrompt::getArgumentos. Implementar esta ação no método mudarDiretorioTrabalho();

R004. O nosso shell deve ser capaz de executar comandos de terceiros, ou seja, outros programas instalados no computador. Essa funcionalidade é cumprida pelo método executarPrograma(), que é chamada por executarComando() caso o comando não seja nenhum dos pré-definidos pela questão 3. Para ficar mais claro, siga a sequência:
R004-a. executarComando() recebe o comando e argumentos digitados pelo usuário;

R004-b. executarComando() verifica se o comando digitado se refere a alguma das funcionalidades embutidas no shell, implementadas na questão 3;

R004-c. Se comando não for nenhum dos embutidos, executarComando() repassa o comando e argumentos para executarPrograma();

R004-d. executarPrograma() obtém uma lista com todos os arquivos do diretório de trabalho atual e verifica se algum deles tem o mesmo nome do comando. Se não houver, o shell indica que o comando ou programa não existe e abre o prompt para o usuário;

R005. Se houver um arquivo com o mesmo nome de comando, executarPrograma verifica se esse arquivo tem permissão de execução. Se não houver, o terminal indica que o arquivo não tem permissão para execução;

R006. Se o arquivo tiver permissão, executarPrograma() cria-se um novo processo;

R007. Quando o processo lançado se encerrar, o shell volta ao prompt, lançando uma mensagem indicando erro na execução do processo filho caso seu valor de retorno seja diferente de 0.
