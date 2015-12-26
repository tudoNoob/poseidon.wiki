##Maven

O Maven é um gerenciador de dependências para a plataforma Java.

* O Maven define uma série de ciclos de vida do build, que na maioria dos casos supri todas as necessidades de um projeto, com raras exceções criando novas etapas no ciclo de vida, os ciclos mais usados são:
                     * clean , limpa a pasta target
                     * test  , esecuta os testes
                     * package , cria o pacote para ser executado ou para fazer o deploy.
             
* estas fases no Maven são executáveis ou seja pode-se executa elas via linha de comando, exemplo:

`mvn clean`

`mvn test`

`mvn clean package`  --> é possível executar