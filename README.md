# Levantamento de ferramentas de PLN na Google Cloud Platform (GCP)

## 1. Objetivo
&ensp; O objetivo desta atividade é realizar um levantamento das ferramentas de PLN presentes em uma nuvem comercial e listar os serviços e um exemplo de aplicação de cada um deles. 

## 2. Nuvem escolhida
&ensp; O Google Cloud Platform é um conjunto de serviços de computação em nuvem oferecido pela Google, que fornece uma série de serviços modulares em nuvem, incluindo computação em nuvem, armazenamento de dados, análise de dados e aprendizado de máquina, juntamente com um conjunto de ferramentas de gerenciamento. A plataforma contém um conjunto de serviços robusto de PLN com documentação clara e acessível, e por isso foi escolhida para realização da atividade.

## 3. Serviços de PLN

&ensp; Foram levantados 8 serviços de PLN relevantes do GCP, os quais são descritos brevemente no quadro abaixo e destrinchados mais profundamente nas subseções a seguir.

<div align="center">

Quadro 1 - Serviços de PLN do Google Cloud Platform (GCP)

| Serviço | Descrição | Documentação |
|:---|:---|:---|
| Cloud Natural Language | A Cloud Natural Language API permite analisar textos usando PLN, identificando sentimentos, entidades, categorias de conteúdo e estruturas sintáticas. | https://docs.cloud.google.com/natural-language/docs?hl=pt-br |
| Dialogflow ES | Plataforma de PLN para criar chatbots e assistentes virtuais integrados a diferentes canais digitais e de voz. | https://docs.cloud.google.com/dialogflow/es/docs?hl=pt-br |
| Dialogflow CX | Plataforma de PLN para criar assistentes virtuais complexos com controle explícito dos fluxos de conversa. | https://docs.cloud.google.com/dialogflow/cx/docs?hl=pt-br |
| Customer Experience Insights | Serviço que analisa conversas da central de atendimento para revelar padrões, melhorar operações e entender o feedback dos clientes. | https://docs.cloud.google.com/contact-center/insights/docs?hl=pt-br |
| Document AI | Plataforma que interpreta documentos e converte informações não estruturadas em dados organizados e analisáveis. | https://docs.cloud.google.com/document-ai/docs?hl=pt-br |
| Cloud Translation | Serviço de tradução automática para integrar textos multilíngues em sites, apps e sistemas. | https://docs.cloud.google.com/translate/docs?hl=pt-br |
| Speech-to-Text | Serviço que transforma fala em texto a partir de arquivos de áudio ou voz capturada. | https://docs.cloud.google.com/speech-to-text/docs?hl=pt-br |
| Text-to-Speech | Serviço que converte texto em fala natural para uso em apps, assistentes virtuais e sistemas de atendimento. | https://docs.cloud.google.com/text-to-speech/docs?hl=pt-br |

</div>

**Fonte**: [Documentação Google Cloud](https://docs.cloud.google.com/).

### Cloud Natural Language

#### Funcionalidades
&ensp; O Cloud Natural Language permite analisar textos em linguagem natural para extrair informações relevantes. O serviço identifica entidades, analisa sentimento do texto, classifica conteúdos em categorias e pode detectar conteúdo sensível ou inadequado. Ele é útil para transformar textos não estruturados em dados analisáveis.

#### Exemplo de aplicação
&ensp; Uma empresa pode usar o Cloud Natural Language para analisar comentários de clientes sobre um atendimento. A partir do texto enviado, o serviço pode identificar entidades citadas, medir se o sentimento é positivo ou negativo, classificar o conteúdo e detectar possíveis problemas na mensagem.

#### Exemplo de chamada HTTP
```bash
curl -X POST \
  "https://language.googleapis.com/v2/documents:annotateText?key=SUA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "document": {
      "type": "PLAIN_TEXT",
      "languageCode": "pt",
      "content": "A Google abriu um novo escritório em São Paulo. O atendimento foi excelente e os clientes ficaram satisfeitos."
    },
    "features": {
      "extractEntities": true,
      "extractDocumentSentiment": true,
      "classifyText": true,
      "moderateText": true
    },
    "encodingType": "UTF8"
  }'
```

### Dialogflow ES

#### Funcionalidades
&ensp; O Dialogflow ES permite criar agentes conversacionais capazes de interpretar mensagens dos usuários, identificar intenções e retornar respostas adequadas. O serviço usa processamento de linguagem natural para entender frases em texto ou áudio, mapear a intenção do usuário e conduzir fluxos simples de conversa.

#### Exemplo de aplicação
&ensp; Uma clínica pode usar o Dialogflow ES para criar um chatbot de agendamento. Quando o usuário envia uma mensagem como “Olá, quero marcar uma consulta”, o agente identifica a intenção de agendamento e pode responder solicitando informações como data, horário e especialidade desejada.

#### Exemplo de chamada HTTP
```bash
curl -X POST \
  "https://dialogflow.googleapis.com/v2/projects/SEU_PROJECT_ID/agent/sessions/demo-session:detectIntent" \
  -H "Authorization: Bearer SEU_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "queryInput": {
      "text": {
        "text": "Olá, quero marcar uma consulta",
        "languageCode": "pt-BR"
      }
    }
  }'
```

### Dialogflow CX

#### Funcionalidades
&ensp; O Dialogflow CX permite criar agentes conversacionais mais avançados, com controle explícito de fluxos, páginas, estados e transições da conversa. O serviço usa processamento de linguagem natural para identificar intenções, capturar parâmetros e conduzir diálogos complexos em diferentes canais de atendimento.

#### Exemplo de aplicação
&ensp; Uma empresa pode usar o Dialogflow CX para criar um assistente virtual de atendimento ao cliente. O usuário pode solicitar um agendamento, tirar dúvidas ou acompanhar uma solicitação, enquanto o agente conduz o fluxo de conversa de forma organizada, mantendo contexto e direcionando o usuário para a próxima etapa adequada.

#### Exemplo de chamada HTTP
```bash
curl -X POST \
  "https://dialogflow.googleapis.com/v3/projects/SEU_PROJECT_ID/locations/global/agents/SEU_AGENT_ID/sessions/demo-session:detectIntent" \
  -H "Authorization: Bearer SEU_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "queryInput": {
      "languageCode": "pt-BR",
      "text": {
        "text": "Olá, quero agendar um horário"
      }
    }
  }'
```

### Customer Experience Insights

#### Funcionalidades
&ensp; O Customer Experience Insights permite analisar conversas de centrais de atendimento para identificar padrões, sentimentos, entidades, tópicos e interações relevantes. O serviço usa processamento de linguagem natural e machine learning para transformar conversas em dados úteis para melhorar a experiência do cliente e a eficiência operacional.

#### Exemplo de aplicação
&ensp; Uma empresa pode usar o Customer Experience Insights para analisar atendimentos feitos por chat ou telefone. Após criar uma análise da conversa, o serviço pode indicar o sentimento do cliente, os principais assuntos tratados e possíveis pontos de melhoria no atendimento.

#### Exemplo de chamada HTTP
```bash
curl -X POST \
  "https://contactcenterinsights.googleapis.com/v1/projects/SEU_PROJECT_ID/locations/us-central1/conversations/CONVERSATION_ID/analyses" \
  -H "Authorization: Bearer SEU_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```

### Document AI	

#### Funcionalidades
&ensp; O Document AI permite processar documentos não estruturados, como PDFs e imagens, para extrair informações em formato estruturado. O serviço pode identificar texto, campos, tabelas, formulários e entidades, facilitando a análise e o uso automatizado dos dados presentes em documentos.

#### Exemplo de aplicação
&ensp; Uma empresa pode usar o Document AI para analisar notas fiscais, contratos ou formulários enviados em PDF. O serviço processa o arquivo, extrai os dados relevantes e transforma essas informações em uma estrutura que pode ser usada por sistemas internos ou dashboards.

#### Exemplo de chamada HTTP
```bash
curl -X POST \
  "https://documentai.googleapis.com/v1/projects/SEU_PROJECT_ID/locations/us/processors/PROCESSOR_ID:process" \
  -H "Authorization: Bearer SEU_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "rawDocument": {
      "content": "BASE64_DO_DOCUMENTO",
      "mimeType": "application/pdf"
    }
  }'
```

### Cloud Translation

#### Funcionalidades
&ensp; O Cloud Translation permite traduzir textos automaticamente entre diferentes idiomas. O serviço identifica e processa conteúdos em linguagem natural, possibilitando a tradução de frases, documentos curtos, páginas web e mensagens em aplicações integradas.

#### Exemplo de aplicação
&ensp; Uma plataforma de atendimento pode usar o Cloud Translation para traduzir comentários de clientes em português para inglês. Assim, equipes internacionais conseguem entender as mensagens, analisar feedbacks e responder usuários em diferentes idiomas.

#### Exemplo de chamada HTTP
```bash
curl -X POST \
  "https://translate.googleapis.com/v3/projects/SEU_PROJECT_ID/locations/global:translateText" \
  -H "Authorization: Bearer SEU_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "contents": [
      "O atendimento foi excelente e os clientes ficaram satisfeitos."
    ],
    "mimeType": "text/plain",
    "sourceLanguageCode": "pt",
    "targetLanguageCode": "en"
  }'
```

### Speech-to-Text

#### Funcionalidades
&ensp; O Speech-to-Text permite converter áudio com fala humana em texto. O serviço reconhece o idioma informado, processa o conteúdo falado e retorna uma transcrição textual, que pode ser usada em análises, buscas, legendas, sistemas de atendimento e outras aplicações.

#### Exemplo de aplicação
&ensp; Uma empresa pode usar o Speech-to-Text para transcrever ligações de atendimento ao cliente. A partir da transcrição, é possível analisar o conteúdo das conversas, identificar reclamações frequentes e aplicar outros serviços de PLN, como análise de sentimento ou extração de entidades.

#### Exemplo de chamada HTTP
```bash
curl -X POST \
  "https://speech.googleapis.com/v1/speech:recognize" \
  -H "Authorization: Bearer SEU_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "config": {
      "encoding": "LINEAR16",
      "sampleRateHertz": 16000,
      "languageCode": "pt-BR"
    },
    "audio": {
      "content": "BASE64_DO_AUDIO"
    }
  }'
```

### Text-to-Speech

#### Funcionalidades
&ensp; O Text-to-Speech permite converter textos escritos em áudio com fala sintetizada. O serviço recebe uma entrada em texto ou SSML, define o idioma e a voz desejada, e retorna um arquivo de áudio que pode ser usado em sistemas de atendimento, acessibilidade e assistentes virtuais.

#### Exemplo de aplicação
&ensp; Uma empresa pode usar o Text-to-Speech em um sistema de atendimento automatizado para transformar mensagens escritas em respostas faladas. Assim, o usuário pode ouvir orientações como boas-vindas, instruções de menu ou informações sobre um serviço.

#### Exemplo de chamada HTTP
```bash
curl -X POST \
  "https://texttospeech.googleapis.com/v1/text:synthesize" \
  -H "Authorization: Bearer SEU_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "input": {
      "text": "Olá, seja bem-vindo ao atendimento."
    },
    "voice": {
      "languageCode": "pt-BR"
    },
    "audioConfig": {
      "audioEncoding": "MP3"
    }
  }'
```

## 4. Considerações finais
&ensp; Em suma, é notável que o conjunto de serviços de PLN da Google Cloud Platform (GCP) possui aplicações relevantes em múltiplos contextos. Nesse sentido, serviços como Dialogflow e Customer Experience Insights oferecem funcionalidades valiosas para incrementar a experiência do usuário. Já os serviços Cloud Natural Language (mais geral) e Document AI (mais focado em documentos) permitem análises profundas com PLN que podem ser aplicadas em diferentes cenários. Por fim, Cloud Translation, Speech-to-Text e Text-to-Speech oferecem funções simples, mas úteis para soluções variadas.

## 5. Referências
GOOGLE CLOUD. Documentação do Google Cloud. Disponível em: https://docs.cloud.google.com/. Acesso em: 5 jun. 2026.

WIKIPÉDIA. Plataforma Google Cloud. Disponível em: https://pt.wikipedia.org/wiki/Plataforma_Google_Cloud. Acesso em: 5 jun. 2026.