# Manual operacional — Portfólio

Revisão: 25/12/2026. Base: documentação versionada consultada. Confira HEAD, CI e configuração vigente antes de agir. Não registre valores de secrets, chaves ou dados pessoais. Em cada mudança, atualize este manual com finalidade, executor, ambiente, pré-requisitos, comando, saída esperada, autorização, falhas, rollback e evidência. Estados documentados não equivalem a validação ao vivo.

## Identidades
Mantenedor GitHub: conteúdo público, traduções, autorização de publicação e dados profissionais. GitHub Pages: hospedagem estática; não há backend/login/conta de serviço documentados. Visitante: consulta portfólio, links profissionais, idioma local; não coleta credenciais.

## Processos
| ID | Por quê | Como / ambiente | Evidência |
|---|---|---|---|
| PORT-01 | Atualizar perfil | Editar HTML/CSS/JS do projeto, atualizar português e inglês | Conteúdo factual e links |
| PORT-02 | Revisar projetos | Incluir apenas demonstrações públicas autorizadas, sem detalhes internos, dados de clientes ou secrets | Links e versão correta |
| PORT-03 | Prévia | Abrir index.html, ou python -m http.server 8000 --bind 127.0.0.1; localhost:8000 | testar mobile/desktop, teclado, dois idiomas e navegação |
| PORT-04 | Publicação | GitHub Pages em Settings > Pages; confirmar fonte/branch antes de commit que publica; aprovação do mantenedor | https://luizcssantos1.github.io/ e Actions/Deployments; estado efetivo não verificado |
| PORT-05 | Recuperar | Reverter mudança com commit novo após revisão, conferir deployment e cache | URL e conteúdo anterior |

Sem pipeline automática de testes confirmada pelo README; não declarar acessibilidade completa. Diferente do site comercial LCS Cloud; não misturar dados privados ou checkout no portfólio.