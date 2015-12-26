## Java

* Baixe o Java no [site](http://www.oracle.com/technetwork/pt/java/javase/downloads/jdk8-downloads-2133151.html).


* Após a instalação verifique em que pasta foi instalado o java. Exemplo: C:/Program Files/Java/jdk_8


* Clique com o botão direito no computador --> propriedades --> variáveis de ambiente --> Nova mas a do sistema.


* Adicione no nome: JAVA_HOME, e no caminho o caminho do java sem o "\bin"


* Ache a variável "PATH" clique em Editar e ao final dos caminhos adicione ";" e "%JAVA_HOME%\bin".

* Abra o terminal e execute o comando 

  `java -version` --> deverá aparecer a versão do java instalada.