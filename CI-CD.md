<br id="inicio">

<h1 align="center">CI/CD</h1>
 <p align="center">
     <a href="#branches">Branches</a> • 
     <a href="#testes">Testes</a>
</p>


<h3 id="#branches">🌱 Branches</h3>

Nome | Descritivo
-- | --
Main | Branch principal, a versão "estável" do código usada em produção, ao realizar um pull request para a mesma, é executado o job para deploy em production.
Hotfix | Branch de correções, usada para corrigir bugs críticos no código que estão afetando o sistema em produção, a branch "main". Quando concluída, ela é excluída após realizar o merge com a "main".  
Pre-release | Branch de homologação, usada como intermédio entre as branches "develop" e "main", na qual é executado o job para deploy em preview quando um pull request é realizado.
Develop | Branch de desenvolvimento, usada para integrar diferentes funcionalidades ou correções antes de mesclá-las com a branch "pre-release".
Tasks | São branches utilizadas para o desenvolvimento de funcionalidades específicas e seguem uma convenção de nome, no caso [Nome do projeto]-[Numero do card]-[Nome do card "opcional"], exemplo "API20231-202-vercel" (Convenção padrão do Jira). Após ser realizado o merge com a "develop" a branch criada para a funcionalidade é deletada.

<br></br>
![API 2023-1 - branchDocumentation](https://github.com/TheAchieversDSM/API-2023.1/assets/88436966/a00d3ef4-af2c-428d-a707-990b68cd854f)
<br></br>


<h3 id="#testes">📝 Testes</h3>
<img src="https://github.com/TheAchieversDSM/API-2023.1/assets/88410321/cc19d99d-8b67-4909-8b1f-0fcd067cb662.gif" width="1200">

### Teste das funcionalidades de criar e visualizar do parâmetro, além de seguir com a atualização e inativação do mesmo. Além disso, temos também outro teste com as mesmas funcionalidades para estação, contando também com verificação da função de login, sendo eles tentativas corretas e incorretas. 
<img src="https://github.com/TheAchieversDSM/API-2023.1/assets/88410321/5b8e16a8-c921-48eb-a385-d861a7dec014" width="1200">
