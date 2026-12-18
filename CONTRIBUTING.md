# Contribuindo com a Ponte Muse ↔ Claude

Que bom que você chegou aqui. Este projeto nasceu para resolver um problema real — dois assistentes de IA trabalhando juntos sem a pessoa usuária virar ponte manual — e ele só melhora com a experiência de quem usa.

Toda ajuda é bem-vinda, de qualquer tamanho.

## Formas de contribuir

- **Relatar um problema:** abra uma issue descrevendo o que aconteceu, o que você esperava e, se possível, um exemplo de tarefa/resultado (sem dados pessoais ou sensíveis).
- **Sugerir melhoria no protocolo:** novos campos no JSON, regras anti-loop melhores, critérios de evidência mais fortes, adaptações para outros pares de assistentes.
- **Compartilhar exemplos:** tarefas reais que funcionaram bem (vídeo, código, revisão, pesquisa) ajudam todo mundo a calibrar o critério de pronto. Anonimize antes de postar.
- **Melhorar a documentação:** clareza, tradução, exemplos para iniciantes, guias de implantação da v1 (pasta compartilhada) e da v2 (API).
- **Mandar código:** validadores de JSON, scripts de inbox/outbox, integrações e testes.

## Antes de abrir um pull request

1. Abra uma issue ou comente em uma existente para alinhar a mudança, principalmente se ela altera o formato JSON ou as regras do protocolo.
2. Mantenha a compatibilidade: o formato de tarefa e resultado é o coração do projeto. Mudanças incompatíveis precisam de justificativa e caminho de migração.
3. Não inclua dados pessoais, senhas, tokens, chaves, códigos ou material privado em exemplos, testes ou commits.
4. Escreva em linguagem simples. Muita gente que usa esta skill não é programadora.
5. Se a mudança afeta comportamento, atualize `SKILL.md`, `PROTOCOLO.md` e o `README.md` juntos.

## Princípios do projeto

- **Quem faz não aprova.** Evidência objetiva sempre.
- **A pessoa usuária decide o irreversível:** publicar, enviar, gastar e apagar só com autorização explícita.
- **Sem loop infinito:** máximo 3 rodadas por tarefa; depois, decisão humana.
- **Simples primeiro:** copiar/colar funciona hoje; automação é evolução, não pré-requisito.
- **Privacidade por padrão:** nenhum dado sensível trafega no JSON.

## Código de conduta

Seja respeitoso e construtivo. Discordar de ideia é ótimo; desrespeitar pessoa, não. Contribuições de iniciantes são especialmente bem-vindas — todo mundo aqui já foi iniciante.

Obrigado por ajudar a comunidade a trabalhar melhor com suas IAs.
