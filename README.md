# Budgeting API | Java e Spring AI

API REST de despesas que permite registrar um gasto por áudio. Em vez de preencher um formulário, você pode gravar uma frase como “Gastei 80 reais no mercado”. A API transcreve a gravação, interpreta o pedido, pode registrar a despesa no MySQL e devolve uma resposta em áudio.

Desenvolvi este projeto como desafio final do bootcamp [Itaú: Java com Inteligência Artificial](https://www.dio.me/bootcamp/itau-java-com-inteligencia-artificial), oferecido pela DIO em parceria com o Itaú. É um projeto de estudo e portfólio, sem integração com sistemas bancários.

## Como funciona

1. O Spring AI envia o áudio para transcrição em português com `whisper-1`.
2. O `ChatClient`, com `gpt-4o-mini`, interpreta o texto e pode chamar os casos de uso Java para registrar uma despesa ou consultar transações por categoria.
3. O Spring Data JPA persiste as transações no MySQL. Os mesmos casos de uso também podem ser acessados pelos endpoints REST em JSON.
4. O modelo `gpt-4o-mini-tts` transforma a resposta em um arquivo MP3.

## Tecnologias

- Java 25, Spring Boot 4.0.5 e Gradle Wrapper
- Spring AI 2.0.0-M4 com modelos da OpenAI
- Spring Web, Spring Data JPA e MySQL
- Docker Compose para o banco de dados local

## Como rodar localmente

Você precisa de **JDK 25**, **Docker com Compose** e uma **chave da API da OpenAI**. Com o Docker em execução, clone o repositório:

```sh
git clone https://github.com/Lucassss9/spring-ai.git
cd spring-ai
```

No Windows (PowerShell):

```powershell
$env:OPENAI_API_KEY = "sua-chave"
.\gradlew.bat bootRun
```

No Linux ou macOS:

```sh
export OPENAI_API_KEY="sua-chave"
./gradlew bootRun
```

A integração do Spring Boot com o Docker Compose usa o `compose.yml` para iniciar o MySQL local. A API fica em `http://localhost:8080`. Não coloque sua chave no código. Para testar o fluxo de voz, use gravações fictícias: o áudio é enviado à OpenAI, e as chamadas podem gerar cobrança na sua conta de API.

## Endpoints

| Método | Rota | O que faz |
| --- | --- | --- |
| `POST` | `/transactions` | Registra uma despesa a partir de um JSON. |
| `GET` | `/transactions/{category}` | Lista as transações de uma categoria. |
| `POST` | `/transactions/ai` | Recebe um áudio no campo `file` e devolve um MP3. |

Categorias aceitas: `GROCERIES` (mercado), `PHARMA` (farmácia) e `AUTO` (automotivo).

**Cadastro manual:** envie `Content-Type: application/json` para `POST /transactions` com um corpo como este:

```json
{"description":"Compras no mercado","category":"GROCERIES","amount":80}
```

**Consulta:** `GET http://localhost:8080/transactions/GROCERIES`.

**Cadastro por voz:** grave uma frase de exemplo, salve o arquivo como `despesa.m4a` na pasta atual e execute (no PowerShell, use `curl.exe`):

```sh
curl -X POST http://localhost:8080/transactions/ai -F "file=@despesa.m4a" -o resposta.mp3
```

## Estrutura do projeto

- [`domain`](src/main/java/dio/budgeting/domain): transações, categorias e contrato do repositório.
- [`application`](src/main/java/dio/budgeting/application): casos de uso de cadastro e consulta.
- [`infrastructure`](src/main/java/dio/budgeting/infrastructure): controller REST e persistência com JPA.
- [`src/test`](src/test): teste de inicialização e exemplos de integração com chat, transcrição, síntese de voz e chamada de ferramentas.

O principal aprendizado foi conectar reconhecimento de fala à mesma lógica de negócio usada pela API REST: o modelo interpreta o pedido, e os casos de uso Java cuidam das operações no banco.
