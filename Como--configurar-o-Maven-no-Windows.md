##Apache Maven

* Pre-requisito ter instalado o Java usando a variável de ambiente JAVA_HOME, verificar esta [página](https://github.com/tudoNoob/poseidon/wiki/Como-configurar-o-Java--no-Windows) da wiki.

* Faça o donwload dos binários do Maven no [site](https://maven.apache.org/download.cgi?Preferred=ftp://mirror.reverse.net/pub/apache/)

* Extraia os arquivos do maven para uma pasta qualquer, exemplo: C:/apache-maven-3.3

* Clique com o botão direito no computador --> properties --> variáveis de ambientes

* Adicione a variável de ambiente M2_HOME com o caminho do maven sem o "\bin"

* Depois vá em PATH e adicione a variável de ambiente M2_HOME ao PATH, exemplo: (Bote sempre ";" ao terminar um caminho), %M2_HOME%\bin;

* Verifique se a instalação foi efetuada com sucesso, executando o seguinte comando no terminal:

`mvn -version`