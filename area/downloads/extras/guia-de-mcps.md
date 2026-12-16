# Guia de MCPs do Cofre de Skills

**Skill é o manual. MCP são as mãos.**

- A **skill** ensina o Claude *como* fazer um trabalho bem feito.
- O **MCP** (Model Context Protocol) é um conector que dá ao Claude *acesso* a uma ferramenta: seu navegador, seu GitHub, seu Notion, seu Figma, sua busca na web.

Juntos, o Claude sabe o que fazer **e** consegue fazer dentro dos seus apps.

---

## Como conectar um MCP

**No app do Claude (site ou desktop)**
1. Abra as configurações e procure **Conectores**.
2. Os conectores oficiais (como Google Drive, Gmail, Agenda e outros do diretório) se conectam com um clique e um login.
3. Para um MCP que não está no diretório, use a opção de **adicionar conector personalizado** e cole o endereço (URL) do servidor indicado na documentação oficial dele.

**No Claude Code (terminal)**
```bash
# Servidor remoto (URL)
claude mcp add --transport http nome https://endereco-do-servidor

# Servidor local (roda no seu computador)
claude mcp add nome -- npx -y nome-do-pacote

# Ver e gerenciar
claude mcp list
claude mcp remove nome
```
Dentro do Claude Code, digite `/mcp` para ver os conectados.

Os nomes de menu mudam entre versões do app. Se não achar, procure "Conectores" ou "MCP" nas configurações.

---

## Regras de segurança (leia antes de instalar)

1. **Prefira servidores oficiais**, mantidos pela própria empresa da ferramenta (GitHub, Notion, Figma, Stripe…).
2. **Dê o mínimo de acesso**: se o MCP só precisa ler, não dê permissão de escrita.
3. **Nunca cole senhas ou chaves de API em conversas.** Use o login oficial (OAuth) ou variáveis de ambiente.
4. **Desconfie de servidores desconhecidos**: em 2026 foram encontradas várias falhas de segurança em servidores MCP populares. Instale só o que você confia.
5. Remova o que não usa.

---

## Os MCPs que mais valem a pena

Selecionados entre os mais usados e mantidos em 2026. Confira sempre a documentação oficial de cada um para o endereço e a instalação atual.

| MCP | Quem mantém | Pra que serve |
|---|---|---|
| **Playwright MCP** | Microsoft | O Claude abre sites, clica, preenche e testa páginas no navegador |
| **Chrome DevTools MCP** | Google (Chrome) | O Claude inspeciona e depura páginas no Chrome |
| **GitHub MCP** | GitHub | Issues, pull requests, busca em código e releases |
| **Context7** | Upstash | Documentação atualizada de bibliotecas, pra o código não usar funções que não existem |
| **Notion** | Notion | Ler e escrever páginas e bancos de dados do Notion |
| **Figma** | Figma | Ler designs e transformar em página ou app |
| **Stripe** | Stripe | Consultar clientes, cobranças e assinaturas |
| **Supabase** | Supabase | Banco de dados e backend pros seus apps |
| **Linear** | Linear | Tarefas e projetos de produto |
| **Sentry** | Sentry | Erros do seu app em produção |
| **Busca na web (Exa, Brave, Tavily ou Perplexity)** | Cada empresa | Pesquisa atualizada com fontes |
| **Conectores do Google (Drive, Gmail, Agenda)** | Diretório do Claude | Seus arquivos, emails e compromissos |

---

## 12 combos prontos: skill + MCP

Cada combo diz **qual skill usar**, **qual MCP conectar** e **o que pedir**.

1. **Pesquisa de verdade**
   Skill `cofre-pesquisa` + MCP de busca (Exa, Brave ou Tavily).
   Peça: *"Pesquisa os 5 principais concorrentes da minha loja e compara preço, oferta e diferencial, com link de cada fonte."*

2. **Espião de concorrente**
   Skill `cofre-campanhas` + Playwright MCP.
   Peça: *"Abre o site desse concorrente, lê a página de vendas e me diz a oferta, o preço, a garantia e os pontos fracos."*

3. **Página que sai do Figma**
   Skill `cofre-paginas` + Figma MCP.
   Peça: *"Pega esse frame do Figma e transforma numa landing page pronta, igual ao design, funcionando no celular."*

4. **Página testada no navegador**
   Skill `cofre-paginas` + Playwright MCP.
   Peça: *"Cria a página e testa no navegador em tamanho de celular e de computador. Corrige o que estiver quebrado."*

5. **App com banco de dados**
   Skill `cofre-apps` + Supabase MCP.
   Peça: *"Cria um app de agendamento que salva os horários num banco de dados, com login pro dono do negócio."*

6. **Programador com documentação certa**
   Skill `cofre-programador` + Context7.
   Peça: *"Implementa o pagamento por Pix usando a documentação atual da biblioteca, sem inventar função."*

7. **Programador no GitHub**
   Skill `cofre-programador` + GitHub MCP.
   Peça: *"Lê as issues abertas, corrige a mais urgente e abre um pull request explicando o que mudou."*

8. **Caça-bug em produção**
   Skill `cofre-programador` + Sentry MCP.
   Peça: *"Vê o erro que mais aconteceu essa semana, acha a causa no código e propõe a correção."*

9. **Relatório de vendas automático**
   Skill `cofre-planilhas` + Stripe MCP.
   Peça: *"Puxa as vendas do mês, mostra o faturamento por produto e quem cancelou a assinatura."*

10. **Ata direto no Notion**
    Skill `cofre-produtividade` + Notion MCP.
    Peça: *"Transforma essa transcrição em ata e salva no Notion, na página Reuniões, com as tarefas e responsáveis."*

11. **Semana organizada com a sua agenda**
    Skill `cofre-produtividade` + conector da Agenda do Google.
    Peça: *"Olha minha agenda da semana e monta um plano com 3 prioridades por dia nos horários livres."*

12. **Email com contexto real**
    Skill `cofre-escrita` + conector do Gmail.
    Peça: *"Lê a conversa com esse cliente e escreve a resposta. Não envia: deixa como rascunho pra eu revisar."*

---

## Dica final

Comece com **um** MCP que resolve uma dor sua de verdade. Conectar dez de uma vez deixa o Claude mais lento e mais confuso sobre qual ferramenta usar.
