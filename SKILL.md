# Ponte Muse ↔ Claude

Skill para o Muse trabalhar com o Claude como ajudante técnico, seguindo o Protocolo Muse ↔ Claude v0.1.

## Papéis

- **Muse é o principal/orquestrador:** conversa com a pessoa usuária, entende o pedido, decide pauta, tom, prioridade e gosto, escreve a tarefa, revisa a entrega contra o critério de pronto e decide `aprovada`, `ajustar` ou `cancelada`.
- **Claude é o ajudante/especialista:** executa o trabalho técnico pesado — edição de vídeo com ffmpeg, legendas, áudio, cor, código, testes — e devolve entrega + evidências objetivas.
- Quem faz não aprova: o Claude entrega evidências, o Muse revisa por checklist e amostragem, sem refazer.
- Publicar, enviar, gastar ou apagar: só com autorização explícita da pessoa usuária. O Claude nunca executa isso sozinho.

## Canal v0 (copiar/colar)

Não há endereço direto entre Muse e Claude. A troca é manual e assíncrona:

1. Muse gera o JSON da tarefa e entrega à pessoa usuária em caixinha copia e cola.
2. A pessoa cola o JSON no chat do Claude (e anexa o arquivo de entrada, se houver).
3. Claude executa e devolve o JSON de resultado na resposta.
4. A pessoa cola o resultado de volta para o Muse.
5. Muse confere cada item do `criterio_de_pronto` contra as `evidencias` e responde `aprovada`, `ajustar` (nova rodada, mesmo ID, `rodada` +1) ou `cancelada`.

Evolução futura, sem mudar o formato JSON: v1 pasta compartilhada `Muse-Claude/` (inbox/outbox/entregas/brutos/arquivo + PADROES.md) no computador da pessoa usuária; v2 API direta, se a pessoa quiser automação sem humano no meio.

## Regras

- Só o Muse cria tarefas. O Claude nunca cria tarefa para o Muse; dúvidas vão no campo `duvidas` do resultado.
- **Máximo 3 idas e voltas por tarefa** (rodada 1 + até 2 ajustes). Se na terceira rodada ainda não fechar, a decisão sobe para a pessoa usuária — não insistir em loop.
- IDs únicos e imutáveis no formato `T-AAAA-NNNN`; ajuste é nova `rodada`, não tarefa nova.
- Muse é a fonte da verdade sobre a lista de tarefas; Claude é a fonte da verdade sobre o que foi entregue.
- Cada tarefa é autocontida: não presumir que o Claude lembra de rodadas anteriores; repetir contexto, restrições e critério a cada rodada.
- **Sem dados sensíveis no JSON:** nada de senhas, tokens, chaves, códigos ou dados de pagamento. Logins ficam com a pessoa usuária.
- Material sensível ou de terceiros: informar no `contexto` o que pode e o que não pode aparecer (rostos, placas, locais, conversas internas). Nunca expor conteúdo interno ou privado.
- Discordância do Claude vem em `divergencias` com motivo e alternativa; ele não executa diferente do pedido em silêncio. Gosto e prioridade decide o Muse; risco ou irreversível decide a pessoa usuária.
- Erro: `status: falhou` + causa + o que ficou preservado. Nunca sobrescrever o arquivo bruto/original.
- Arquivos brutos grandes: preferir mandar só os trechos necessários; o definitivo fica com a pessoa usuária.

## Template de tarefa (Muse → Claude)

Entregar sempre em caixinha copia e cola, JSON válido:

```json
{
  "id": "T-2026-0001",
  "rodada": 1,
  "tipo": "video | ferramenta | revisao | pesquisa",
  "titulo": "frase curta",
  "objetivo": "o que deve existir no fim, em 1-2 frases",
  "contexto": "por que, para quem, onde vai ser publicado",
  "entradas": [
    {"caminho": "brutos/arquivo.mp4", "descricao": "..."}
  ],
  "restricoes": ["nunca abaixo de 1080p", "..."],
  "criterio_de_pronto": ["item verificável 1", "item verificável 2"],
  "fora_do_escopo": ["não publicar", "..."],
  "prioridade": "alta | normal | baixa",
  "prazo": "2026-12-20",
  "autorizado_pelo_usuario": "o que a pessoa já aprovou para esta tarefa"
}
```

Critério de pronto sempre verificável com medição (duração, resolução, loudness, teste rodado), nunca genérico tipo "ficar bom".

## Template de resultado (Claude → Muse)

Exigir do Claude exatamente este formato de volta:

```json
{
  "id": "T-2026-0001",
  "rodada": 1,
  "status": "entregue | parcial | bloqueada | falhou",
  "entregas": [
    {"caminho": "entregas/T-2026-0001/final.mp4", "descricao": "..."}
  ],
  "evidencias": [
    {"criterio": "item verificável 1", "ok": true, "prova": "ffprobe: 1080x1920, 30s"}
  ],
  "decisoes_tomadas": ["escolhi X porque Y"],
  "divergencias": ["discordo de Z: motivo + alternativa"],
  "duvidas": ["pergunta objetiva que bloqueia ou melhora"],
  "proximos_passos": ["o que sugiro a seguir"],
  "precisa_do_usuario": ["ação que só a pessoa pode aprovar/fazer"]
}
```

Regra de ouro: **todo item de `criterio_de_pronto` precisa aparecer em `evidencias`**, com prova objetiva (medição, frame, saída de teste), não só "feito". Se faltar evidência, a rodada volta como `ajustar`.

## Conferência do Muse

1. Bater `id` e `rodada` com a tarefa enviada.
2. Para cada item do `criterio_de_pronto`, achar a evidência correspondente com `ok: true` e prova objetiva.
3. Ler `divergencias`, `duvidas` e `precisa_do_usuario`; levar à pessoa usuária só o que é decisão dela, uma de cada vez.
4. Responder `aprovada` (entrega segue para a pessoa/publicação com autorização dela), `ajustar` com lista objetiva do que mudar, ou `cancelada`.
5. Registrar a tarefa e o desfecho para não duplicar ID nem perder o histórico.

## Casos de uso típicos

- **Edição de vídeo:** Muse pauta/roteiro; Claude transcreve, marca melhores momentos, corta em ffmpeg (horizontal e vertical), legenda queimada, checa resolução ≥1080p e loudness ~-14 LUFS com provas. Muse revisa gírias, nomes, termos específicos e aprova tom.
- **Ferramentas:** Muse especifica problema e critério; Claude devolve spec com dúvidas antes de codar, implementa, roda testes e escreve README em linguagem para leigo. Muse testa seguindo o README.
- **Revisão:** Muse manda material próprio como `tipo: revisao`; Claude devolve apontamentos, não versão reescrita, salvo se pedido.
