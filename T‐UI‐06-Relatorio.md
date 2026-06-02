<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Relatório de Execução de Teste de Interface — Cadastro de Usuário: Senhas Diferentes</h1>
<h2>Teste</h2>
<p><strong>T-UI-06 — Cadastro com senhas diferentes exibe erro de validação</strong></p>
<h2>Responsável</h2>
<p>Arthur Silva</p>
<h2>Interface testada</h2>
<pre><code class="language-text">/cadastro
</code></pre>
<h2>Ferramentas utilizadas</h2>

Item | Valor
-- | --
Ferramenta | Robot Framework
Biblioteca | SeleniumLibrary
Navegador | Google Chrome
Ambiente | Localhost
URL inicial | http://localhost:5173/cadastro
Arquivo de teste | testes_arthur_silva.robot


<h2>Conclusão</h2>
<p>O teste automatizado validou corretamente o comportamento de rejeição do cadastro quando o campo Confirmação de senha contém um valor diferente do campo Senha. O comportamento obtido foi compatível com o resultado esperado, pois a mensagem <strong>"As senhas não coincidem"</strong> foi exibida e o sistema não realizou o redirecionamento para <code>/dashboard</code>, mantendo o usuário na página de cadastro e preservando a integridade da regra de validação.</p></body></html><!--EndFragment-->
</body>
</html>