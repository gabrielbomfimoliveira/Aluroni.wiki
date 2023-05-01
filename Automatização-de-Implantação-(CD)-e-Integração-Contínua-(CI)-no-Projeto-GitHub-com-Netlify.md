## **Introdução**
Esta wiki tem como objetivo explicar os conceitos e configurações de Integração Contínua (CI) e Implantação Contínua (CD) aplicadas no nosso projeto hospedado no GitHub e implantado com o Netlify. Esses processos são essenciais para garantir a qualidade, estabilidade e eficiência do código em nosso projeto.

**Integração Contínua (CI)?**

_É a prática em que as mudanças no código são integradas e testadas regularmente. Por exemplo: sempre que eu faço um novo commit é verificado,
se as alterações mantem o funcionamento da aplicação como anteriormente._

**Implantação Contínua (CD)?**

_garante que o aplicativo esteja sempre pronto para ser lançado e funcione corretamente em um ambiente de produção._


Como configurei CI/CD no nosso projeto usando o Netlify?
1. Conexão com o repositório GitHub

![image](https://user-images.githubusercontent.com/81661415/235521427-85a68bbc-4f1d-4a22-aa72-14cf7aa6c9b3.png)


No Netlify, vinculei o projeto Aluroni ao repositório GitHub que contém o código-fonte. Isso permite que o Netlify monitore as mudanças no repositório e inicie os processos de CI/CD sempre que um novo commit for feito.

![image](https://user-images.githubusercontent.com/81661415/235521307-f2d75c88-5525-457c-a5fc-d68badb32e3f.png)


2. Configuração de compilação e implantação
No painel de configurações do Netlify, especifiquei os comandos de compilação e o diretório de publicação para o nosso projeto. Para um projeto React, o comando de compilação geralmente é npm run build e o diretório de publicação é build. Essas configurações informam ao Netlify como construir e implantar nosso projeto corretamente.

3. Integração contínua
A integração contínua é ativada por padrão no Netlify. Sempre que eu fizer um commit no repositório GitHub, o Netlify detecta automaticamente a mudança e inicia um novo processo de compilação e teste. Se a compilação e os testes forem bem-sucedidos, o Netlify prosseguirá para a etapa de implantação contínua.

4. Implantação contínua
Após uma compilação bem-sucedida e a aprovação dos testes, o Netlify inicia o processo de implantação contínua. O aplicativo é implantado em um ambiente de produção e fica acessível através de uma URL gerada pelo Netlify.