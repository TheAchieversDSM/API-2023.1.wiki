<br id="inicio">

<h1 align="center">CI/CD</h1>
 <p align="center">
     <a href="#devops">Devops</a> • 
     <a href="#ferramentas">Ferramentas</a> • 
     <a href="#branches">Branches</a> • 
     <a href="#testes">Testes</a>
</p>

<h3 id="#devops">♾ O que é DevOps?</h3>
<p>
DevOps é uma abordagem que busca integrar equipes de desenvolvimento e operações para promover uma cultura de colaboração contínua e acelerar o ciclo de vida do desenvolvimento de software. Uma das práticas-chave no contexto do DevOps é a integração e entrega contínua (CI/CD), que envolve a automação de processos, como a compilação, teste e implantação, para permitir a entrega rápida e confiável de novas funcionalidades.
</p>

<h3 id="#ferramentas">🛠 Ferramentas</h3>

Nome | Função | Descritivo |
-----|--------|------------|
JIRA | Gerenciamento de Atividades de Projetos | Com o objetivo de auxiliar equipes no planejamento, acompanhamento e rastreamento de tarefas e eventuais problemas ao longo desenvolvimento de software.
Github Actions | Automação de fluxos | Com objetivo de permitir que as equipes automatizem e gerenciem tarefas repetitivas ou complexas relacionadas ao desenvolvimento de software.
Cypress | Teste de Integração | Com objetivo de permitir que as equipes realizem testes automatizados eficientes e confiáveis na interface de usuário de seus aplicativos.
SonarCloud | Teste de Qualidade | Como objetivo de ajudar as equipes de desenvolvimento a melhorar a qualidade do código de seus projetos. 
Vercel | Deploy | Com objetivo de simplificar o processo de implantação e fornecer um ambiente de hospedagem escalável e confiável para aplicativos web. 

<p>
A integração das ferramentas citadas anteriormente proporciona um fluxo de trabalho ágil e eficiente no desenvolvimento de software, sinergizando com a metodologia Scrum. 
</p>
<p>
Essa integração resulta em um workflow mais colaborativo e confiável, permitindo que as equipes desenvolvam e entreguem um software de alta qualidade de maneira rápida e consistente, mantendo-se sempre alinhado com os princípios de DevOps.
</p>

##### 🔗 Para mais informações, acesse nossa documentação por <a href="https://github.com/TheAchieversDSM/API-2023.1/blob/main/images/CI-CD.pdf">aqui</a>.

<h3 id="#branches">🌱 Branches</h3>

Nome | Descritivo
-- | --
Main | Branch principal, a versão "estável" do código usada em produção, ao realizar um pull request para a mesma, é executado o job para deploy em production.
Hotfix | Branch de correções, usada para corrigir bugs críticos no código que estão afetando o sistema em produção, a branch "main". Quando concluída, ela é excluída após realizar o merge com a "main".  
Pre-release | Branch de homologação, usada como intermédio entre as branches "develop" e "main", na qual é executado o job para deploy em preview quando um pull request é realizado.
Develop | Branch de desenvolvimento, usada para integrar diferentes funcionalidades ou correções antes de mesclá-las com a branch "pre-release".
Tasks | São branches utilizadas para o desenvolvimento de funcionalidades específicas e seguem uma convenção de nome, no caso [Nome do projeto]-[Numero do card]-[Nome do card "opcional"], exemplo "API20231-202-vercel" (Convenção padrão do Jira). Após ser realizado o merge com a "develop" a branch criada para a funcionalidade é deletada.

<br></br>
<img src="https://github.com/TheAchieversDSM/API-2023.1/assets/88436966/247c7e5e-cd29-4757-bb91-1c662250d0cb" width="1200">

<br></br>


<h3 id="#testes">📝 Testes</h3>

#### Gerenciamento de Atividades de Projeto: Jira
<p>O Jira é uma ferramenta completa que auxilia no gerenciamento de atividades referentes a um projeto específico, facilitando a visualização do andamento do mesmo para o Scrum Master, no caso da metodologia ágil.</p>
<p>Nele é possível fazer uma documentação inicial sobre o projeto com todas as informações necessárias para o melhor desenvolvimento, sem desvios dos requisitos, listando objetivo, indicadores de sucesso e muito mais, além do link com os épicos, visão macro da tarefa, que, ao clicar, evidencia as tarefas referentes a ele.</p>
<p>Dentro das tarefas, também é possível ver os commits, branches e deploys relacionados a cada uma delas, facilitando o <em>tracking</em>.</p>

<img src="https://github.com/TheAchieversDSM/API-2023.1/assets/88410321/be6daaee-93f4-45bf-addc-769ded5b2019" width="1200">

#### Automação de testes: Github Actions
<p>O Github Actions está presente tanto no respositório do Back-end, quanto do Front-end e vem para facilitar a vida da equipe desenvolvedora por meio da automatização dos testes e, ao mesmo tempo, integrando outros testes presentes no projeto, como o de integração, de qualidade e, inclusive, o de deploy.</p>
<img src="https://github.com/TheAchieversDSM/API-2023.1/assets/88410321/cc19d99d-8b67-4909-8b1f-0fcd067cb662.gif" width="1200">

#### Teste de integração: Cypress
<p>Por meio do script do Github Actions, o teste do Cypress é rodado e um teste de coverage também é gerado.</p>
<p>Teste das funcionalidades de criar e visualizar de estações, além de seguir com a atualização e inativação do mesmo, contando também com verificação da função de login, sendo eles tentativas corretas e incorretas.</p>
<img src="https://github.com/TheAchieversDSM/API-2023.1/assets/88410321/5b8e16a8-c921-48eb-a385-d861a7dec014" width="1200">

#### Teste de Qualidade: SonarCloud
<p>Após cada merge, o SonarCloud, já que está relacionado ao repositório do Front-end, faz um diagnóstico do código-fonte e já determina quantidade de bugs, manutenções futuras, códigos duplicados e até mesmo falhas de segurança, sendo este primordial para funcionar, uma vez que não passa no teste caso tenha outro resultado além de 100%.</p>
<img width="1200" alt="image" src="https://github.com/TheAchieversDSM/API-2023.1/assets/88410321/4b634b4e-993d-4aed-b86d-3530a9c44d69">
<img width="1200" alt="image" src="https://github.com/TheAchieversDSM/API-2023.1/assets/88410321/b3412e81-97ad-4e83-9a25-eb9b7795da47">

#### Deploy: Vercel
<p>O último estágio da integração contínua é o deploy e, para o front-end, foi utilizado o Vercel.</p>
<p>Para o deploy ser o mais acurado possível e prevenir falhas quando em produção, por meio de um script do Github Actions, o processo só é finalizado se o teste de integração e qualidade passarem sem erros.</p>
<p>O sistema pode ser acessado por esse <a href="https://theachievers-front-end.vercel.app/">link</a></p>

<img width="1200" alt="image" src="https://github.com/TheAchieversDSM/API-2023.1/assets/88410321/cd7ce86f-589a-455f-9af7-9785ad10d9e7">