# Ponte Muse ↔ Claude

Uma skill aberta para dois assistentes de IA trabalharem juntos sem virar bagunça: **Muse é o principal/orquestrador** e **Claude é o ajudante técnico**.

A ideia nasceu de um problema real de criador de conteúdo: um assistente conhece a pessoa, o tom, as redes e as prioridades; o outro é forte no trabalho técnico pesado, como edição de vídeo, legendas, áudio, código e testes. Sem um protocolo, a pessoa usuária vira ponte manual, copiando pedidos soltos de um lado para o outro e conferindo tudo no olho.

A Ponte Muse ↔ Claude resolve isso com um formato simples e verificável:

1. O Muse gera uma tarefa em JSON, com objetivo, contexto, restrições e **critério de pronto verificável**.
2. A pessoa cola a tarefa no Claude (e anexa os arquivos de entrada, se houver).
3. O Claude executa e devolve um resultado em JSON, com entregas e **evidências objetivas** para cada critério.
4. O Muse confere item a item e responde `aprovada`, `ajustar` ou `cancelada`.
5. No máximo **3 idas e voltas** por tarefa. Se não fechar, a decisão volta para a pessoa usuária — nada de loop infinito entre IAs.

## Para que serve

- **Edição de vídeo:** pauta e roteiro de um lado; transcrição, cortes, legendas, cor, áudio e medições de qualidade do outro.
- **Ferramentas e código:** especificação clara de um lado; implementação, testes e README do outro.
- **Revisão:** um produz, o outro revisa com apontamentos — quem faz não aprova o próprio trabalho.
- **Pesquisa e texto longo:** tarefas autocontidas, com critério de pronto e evidências.

## Arquivos deste repositório

- [`SKILL.md`](SKILL.md) — a skill pronta para usar, com papéis, regras e templates de tarefa e resultado.
- [`skill.yaml`](skill.yaml) — metadados da skill.
- [`PROTOCOLO.md`](PROTOCOLO.md) — o protocolo completo: arquitetura, formato de troca, divisão de papéis, limites, riscos e implantação passo a passo.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — como ajudar a melhorar.
- [`LICENSE`](LICENSE) — licença MIT.

## Como usar (v0, copiar/colar)

1. Instale ou copie o conteúdo de `SKILL.md` no seu assistente principal.
2. Peça a tarefa normalmente, em linguagem comum.
3. O assistente principal devolve o JSON da tarefa em uma caixinha copia e cola.
4. Cole o JSON no Claude, anexando os arquivos de entrada quando houver.
5. Cole o JSON de resultado de volta no assistente principal para conferência.

O formato JSON não muda nas evoluções previstas: **v1** com pasta compartilhada (`inbox/`, `outbox/`, `entregas/`) e **v2** com chamada direta de API, para quem quiser automação sem humano no meio.

## Regras de ouro

- **Todo critério de pronto precisa de evidência objetiva** — medição, frame, saída de teste. “Feito” sozinho não basta.
- **Sem dados sensíveis no JSON:** nada de senhas, tokens, chaves, códigos ou dados de pagamento.
- **Publicar, enviar, gastar ou apagar** só com autorização explícita da pessoa usuária.
- **Máximo 3 rodadas por tarefa.** Depois disso, quem decide é a pessoa, não as IAs.

## Contribua

Este projeto é aberto de propósito. Se você usa dois assistentes, cria conteúdo, edita vídeo ou constrói ferramentas com IA, sua experiência vale muito aqui: abra uma issue, sugira melhoria no protocolo, compartilhe um exemplo de tarefa que funcionou ou mande um pull request. Veja [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Autor

Emerson Roberto de Souza — criador de conteúdo que precisava dos dois assistentes trabalhando juntos e resolveu abrir a solução para a comunidade.

## Licença

MIT. Use, copie, melhore e compartilhe — mantendo o aviso de copyright.
