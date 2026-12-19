# GenAI Programs: Quick Refresher

One-file summary of every concept used in `GenAI/Programs/`, with trimmed snippets taken from your own programs. Each section says **what the idea is**, shows **the snippet**, and lists the **source file** and **gotchas** I noticed while reading.

> Paths are relative to `GenAI/Programs/`. Snippets are shortened; open the source file for the full version.
> Many programs use older LangChain APIs (`LLMChain`, `initialize_agent`, `ConversationBufferMemory`). Appendix A maps each to its current replacement. Check against the version you have installed.

---

## Contents

| # | Concept | Main source files |
|---|---------|-------------------|
| 0 | Setup and secrets | `Common/Config.py`, `G-LC-GeminiAstronomer.py` |
| 1 | Calling an LLM | `Models/llm.py`, `G-Gemini-Recipe.py` |
| 2 | Prompt templates | `Models/Prompts/Gemini.py`, `LC_01-...` |
| 3 | LCEL chains (`prompt \| llm \| parser`) | `G-LC-*`, `LC_01-...`, `LC_00-WriteCode.py` |
| 4 | Runnables (Lambda, Sequence, Map, Branch, custom) | `LangchainConcepts/RunnableSequence.py`, `Agentic-AI/LoanAssist/Eligibility.py` |
| 5 | Legacy chains vs LCEL | `LC-SimpleSqChain.py`, `Langchain/*` |
| 6 | Structured output | `LC_00-Test2.py`, `Agent-AI-...Structured-Extraction.py`, `LC_07-...`, `G-Gemini-Recipe.py` |
| 7 | Prompt chaining with a gate | `LC_07-PromptChaining.py` |
| 8 | Loading and splitting documents | `Models/URLLoader.py`, `PDFReader.py`, `GitHubLoader.py`, `Text.py` |
| 9 | Embeddings and vector stores | `Models/Text.py`, `Text-To-Vector.py`, `Agent-AI-...Structured-Extraction.py` |
| 10 | RAG | `LC_03-PDF-Read-QnA.PY`, `LC_04-GitHubCodeReviewer.py` |
| 11 | Hugging Face local models | `HF_01_TextSummarizer.py`, `HF_02_LC-TopicExplain.py` |
| 12 | Agents and tools | `LC_05-*`, `LC_06-*`, `AgentOrchestration/.../orchestrator.py` |
| 13 | Text-to-SQL | `Common/Database.py`, `Models/LCGNaturalSQL.py`, `LC-G-NaturalSQL.py` |
| 14 | MCP | `MCP/Real-Time-Stock-Advisor.py` |
| 15 | Streamlit UIs | `Streamlit/*`, `G-LC-GeminiChat.py` |
| 16 | Loan advisor mini-project | `Agent-AI-*`, `Agentic-AI/*`, `loanProducts.py` |
| 17 | Utility: Medium to Markdown | `MediumToGIT/download.py` |
| A | Old API to current API cheat sheet | |
| B | Bugs and gotchas by file | |
| C | File to concept index (all 52 .py) | |

---

## 0. Setup and secrets

**Idea:** every program needs an API key. Load it from the environment, never from source code.

Pattern already used in your Streamlit programs (this is the one to standardise on):

```python
from dotenv import load_dotenv
load_dotenv()                      # reads GOOGLE_API_KEY etc. from a local .env file
llm = ChatGoogleGenerativeAI(model="gemini-2.0-flash", temperature=0)
```

`.env` (never commit; add `.env` to `.gitignore`):

```
GOOGLE_API_KEY=...
LANGCHAIN_API_KEY=...
```

**Source:** `G-LC-GeminiAstronomer.py`, `G-LC-GeminiChat.py`.

**Gotchas:**
- `Common/Config.py` (and copies in `LoanChain.py`, `orchestrator.py`, `Real-Time-Stock-Advisor.py`) pass the *key itself* as the prompt text of `getpass(...)`, and also assign it to a module constant. Both put the secret in source. Use `load_dotenv()` or `os.environ[...]` and `getpass("Enter GOOGLE_API_KEY: ")`.
- `Config.py` is imported for its side effects (`from Common import Config`). That works, but it hides where the environment gets set.

---

## 1. Calling an LLM

### 1a. Through LangChain (the helper you reuse everywhere)

```python
class llm:
    def get_Gemini_model(modelName="gemini-2.0-flash"):
        return ChatGoogleGenerativeAI(model=modelName, temperature=0, max_tokens=None)

# usage
geminiModel = llm.get_Gemini_model()
print(geminiModel.invoke("Hello").content)
```

`temperature=0` makes output near-deterministic, which is right for extraction and classification. Raise it for creative text.

**Source:** `Models/llm.py`.
**Gotchas:** methods inside `class llm` have no `self` and no `@staticmethod`; they only work when called on the class. A plain module-level function (you already have one at the bottom of the file) is simpler. The file also imports `ChatModel`, which I don't believe exists in `langchain_core`; the base class is `BaseChatModel`.

### 1b. Native Google SDK with a response schema

```python
from google import genai
from pydantic import BaseModel

class Recipe(BaseModel):
    recipe_name: str
    ingredients: list[str]

client = genai.Client(api_key=GOOGLE_API_KEY)
response = client.models.generate_content(
    model="gemini-2.0-flash",
    contents="List a few popular cookie recipes, and include the amounts of ingredients.",
    config={"response_mime_type": "application/json",
            "response_schema": list[Recipe]},
)
my_recipes: list[Recipe] = response.parsed     # already validated objects
```

**Source:** `G-Gemini-Recipe.py`. This is *schema-constrained generation*: the model is forced to return JSON that matches the Pydantic class, so you skip text parsing.

---

## 2. Prompt templates

**Idea:** a template is a string with `{placeholders}`. Chat templates carry roles (system / human).

```python
from langchain.prompts import PromptTemplate
from langchain_core.prompts import ChatPromptTemplate

def Prompt(text: str):
    return PromptTemplate.from_template(text)

def Prompt_System_Human(systemText: str, HumanText: str):
    return ChatPromptTemplate.from_messages([("system", systemText),
                                             ("human", HumanText)])
```

Using them:

```python
template = "You are a helpful assistant that translates {input_language} to {output_language}."
chat_prompt = Prompt_System_Human(template, "{text}")
```

- **System** message = role and rules. **Human** message = the task.
- Put variables only where values change; keep instructions fixed.

**Source:** `Models/Prompts/Gemini.py`, `LC_01-Basic-TranslatornGrammerCheck.py`, `G-LC-GeminiAstronomer2.py`.
**Gotcha:** in `LC_07`, f-strings put the user text *inside* the template (`f"{user_input}"`). If that text contains `{` or `}`, templating breaks. Pass it as a variable instead.

---

## 3. LCEL chains (`prompt | llm | parser`)

**Idea:** the `|` operator pipes the output of one runnable into the next. A chain is itself a runnable, so you call `.invoke({...})`.

```python
chain = prompt | gemini_model                    # returns an AIMessage
response = chain.invoke({"text": "I love programming.",
                         "input_language": "English",
                         "output_language": "French, Hindi"})
print(response.content)

# add a parser to get a plain string
from langchain_core.output_parsers import StrOutputParser
chain = prompt | llm | StrOutputParser()
```

A second chain from the same file, a grammar checker:

```python
GrammerChecker = chat_prompt_GrammerCheck | gemini_model
GrammerChecker.invoke({"text": "Get out house my you"})
```

A chain that writes code in a language chosen by the function:

```python
def write_cSharp_code(text: str):
    prompt = Prompt("Write c# code for the following task:\n{input_text}\n\nCode:")
    chain = prompt | geminiModel
    print(chain.invoke({"input_text": text}))
```

**Source:** `LC_01-...`, `LC_00-WriteCode.py`, `G-LC-Gemini-TopicExplainer.py`, `G-LC-GeminiAstronomer*.py`.
**Remember:** `invoke` takes a **dict whose keys match the template variables**. Output of a chat model is an `AIMessage`; use `.content` for text.

---

## 4. Runnables

All of these implement `.invoke()`, so they compose with `|` and with each other.

### 4a. `RunnableLambda`: wrap any function

```python
from langchain_core.runnables import RunnableLambda
to_upper   = RunnableLambda(lambda x: x.upper())
add_suffix = RunnableLambda(lambda x: f"{x} - processed")
```

### 4b. `RunnableSequence`: steps in order

```python
pipeline = RunnableSequence(first=to_upper, last=add_suffix)
pipeline.invoke("hello world")        # "HELLO WORLD - processed"
```

A loan check pipeline with several middle steps. If any step raises, the pipeline stops:

```python
loan_pipeline = RunnableSequence(
    first=RunnableLambda(check_age),
    middle=[RunnableLambda(check_documents), RunnableLambda(verify_documents)],
    last=RunnableLambda(approve_loan),
)
loan_pipeline.invoke(applicant)
# {'status': 'Approved', 'applicant': 'Ravi'}
```

Equivalent shorthand: `check_age_r | check_docs_r | verify_r | approve_r`.

### 4c. `RunnableMap` (also called `RunnableParallel`): same input, many outputs

```python
doc_checks = RunnableMap({
    "id_check":      RunnableLambda(lambda x: "id_proof" in x["documents"]),
    "income_check":  RunnableLambda(lambda x: "income_proof" in x["documents"]),
    "address_check": RunnableLambda(lambda x: "address_proof" in x["documents"]),
})
doc_checks.invoke(applicant)   # {'id_check': True, 'income_check': True, 'address_check': False}
```

### 4d. `RunnableBranch`: if / else routing

```python
branch = RunnableBranch(
    (lambda x: x.get("documents_verified", False), approve),   # (condition, runnable)
    default=reject,                                            # fallback
)
```

### 4e. Custom `Runnable` class: your own step

```python
from langchain_core.runnables import Runnable
class LoanEligibilityChecker(Runnable):
    def invoke(self, user_data: Dict) -> Dict:
        result = {"eligible": True, "reasons": []}
        if user_data["income"] < ELIGIBILITY_RULES["min_income"]:
            result["eligible"] = False
            result["reasons"].append("Income below minimum threshold.")
        ...
        return result
```

Rules live in a dict (`ELIGIBILITY_RULES`), so changing policy doesn't change code. This is the **rules engine decides, LLM explains** pattern (see section 16).

**Source:** `LangchainConcepts/RunnableSequence.py`, `Agentic-AI/LoanAssist/Eligibility.py`.
**Gotcha:** custom `Runnable` subclasses should also implement `invoke(self, input, config=None, **kwargs)`; yours works for direct calls.

---

## 5. Legacy chains vs LCEL

**Old style** (`LLMChain` + `SimpleSequentialChain`): output of chain 1 becomes the only input of chain 2.

```python
chain_one = LLMChain(llm=llm, prompt=PromptTemplate(input_variables=["genre"], template=template))
chain_two = LLMChain(llm=llm, prompt=PromptTemplate(input_variables=["genres"], template=template2))
overall_chain = SimpleSequentialChain(chains=[chain_one, chain_two], verbose=True)
overall_chain.run('Romance')
```

**Same thing with LCEL** (current approach):

```python
chain = prompt1 | llm | StrOutputParser() | (lambda g: {"genres": g}) | prompt2 | llm | StrOutputParser()
chain.invoke({"genre": "Romance"})
```

**Source:** `LC-SimpleSqChain.py`, `Langchain/SimpleSequentialChain.py`.
**Gotchas:**
- `LLMChain`, `SimpleSequentialChain` and `.run()` are deprecated.
- `Langchain/Test/SimpleChainWithoutClass.py` passes `RunnableLambda`s to `SimpleSequentialChain`, which expects `Chain` objects. The LCEL version is simply `extract_keywords | sort_keywords`.
- `Langchain/Test/SimpleChainResuableClass.py` subclasses `Chain` without defining `input_keys`, `output_keys` and `_call`, so it can't be instantiated. Compare with `CustomChain` in `LC-G-NaturalSQL.py`, which does define them.
- `SimpleSequentialChain.py` uses `sys.path.insert(0, 'GenAI\Programs\...')`, a Windows-only path hack. Run from `Main/` or install the package instead.

---

## 6. Structured output

Four ways to turn model text into typed data, from oldest to newest:

### 6a. `StructuredOutputParser` + `ResponseSchema`: format instructions in the prompt

```python
response_schemas = [
    ResponseSchema(name="name",    description="The name of the person"),
    ResponseSchema(name="age",     description="The age of the person in years"),
    ResponseSchema(name="hobbies", description="A list of hobbies the person enjoys"),
]
output_parser = StructuredOutputParser.from_response_schemas(response_schemas)
format_instructions = output_parser.get_format_instructions()   # goes into the prompt
parsed = output_parser.parse(response.content)                   # dict
```

### 6b. `PydanticOutputParser`: same idea with validation

```python
class UserProfile(BaseModel):
    income: int = Field(..., description="Monthly income in INR")
    credit_score: int = Field(..., description="Credit score")
    car_model: str = Field(..., description="Desired car model")

parser = PydanticOutputParser(pydantic_object=UserProfile)
prompt = extraction_prompt.format(user_input=..., format_instructions=parser.get_format_instructions())
profile = parser.parse(llm.invoke(prompt).content)               # UserProfile object
```

### 6c. `.with_structured_output(Model)`: the model does it natively (preferred)

```python
geminiModel = llm.get_Gemini_model().with_structured_output(EventExtraction)
result = (prompt | geminiModel).invoke({...})     # result is an EventExtraction object
result.is_calendar_event, result.confidence_score
```

### 6d. Native SDK `response_schema` (section 1b).

**Choose:** use 6c or 6d when the model supports it; 6a/6b only for models without tool or JSON support.
**Source:** `LC_00-Test2.py`, `Agent-AI-AutoLoanAdvisorAgent-Structured-Extraction.py`, `LC_07-PromptChaining.py`, `G-Gemini-Recipe.py`.
**Gotchas:** in `LC_00-Test2.py`, `geminiModel(prompt.to_messages())` calls the model directly (deprecated); use `.invoke(...)`. In the Structured-Extraction file, `loan_products` is used but never imported (`from loanProducts import loan_products` is missing), and `GoogleGenerativeAIEmbeddings` should come from `langchain_google_genai`.

---

## 7. Prompt chaining with a gate

**Idea:** split a task into several small LLM calls, and put a **gate** (plain `if`) between them so you stop early when step 1 says the input isn't relevant.

```
user text ──► (1) extract: is this a calendar event? confidence?
                │ gate: is_calendar_event and confidence ≥ 0.7 ?
                ├─ no  ──► stop / warn
                └─ yes ──► (2) parse details (name, ISO date, duration, participants)
                              └──► (3) generate confirmation message
```

```python
initial_extraction = extract_event_info(user_input)
if not initial_extraction.is_calendar_event or initial_extraction.confidence_score < 0.7:
    logger.warning("Gate check failed")
else:
    event_details = parse_event_details(initial_extraction.description)
    confirmation  = generate_confirmation(event_details)
```

Details worth reusing:
- Each step has its **own Pydantic schema** (`EventExtraction`, `EventDetails`, `EventConfirmation`).
- The current date is injected into the system prompt (`"Today is Tuesday, ..."`) so "next Tuesday" resolves correctly.
- `logging.basicConfig(...)` with `logger.info/warning` gives you a trace of the flow.

**Source:** `LC_07-PromptChaining.py`.
**Gotcha:** the `else:` branch at the bottom contains `if confirmation: ... else: print("This doesn't appear to be a calendar event")`. That message belongs in the *gate-failed* branch.

---

## 8. Loading and splitting documents

| Source | Loader | File |
|--------|--------|------|
| Web page | `WebBaseLoader(url)` | `Models/URLLoader.py` |
| PDF | `PyPDFLoader(path)` | `Models/PDFReader.py` |
| GitHub repo (`.md` files) | `GithubFileLoader(repo, branch, access_token, file_filter=...)` | `Models/GitHubLoader.py` |

Summarise a web page in a few lines:

```python
loader = WebBaseLoader(url)
docs = loader.load()
summarize_chain = load_summarize_chain(model, chain_type="stuff")   # "stuff" = put all text in one prompt
summary = summarize_chain.invoke(docs)
```

Split into chunks before embedding:

```python
text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=100)
split_docs = text_splitter.split_documents(documents)
```

- `chunk_size=500` is characters per chunk. `chunk_overlap=100` repeats the tail of one chunk at the start of the next so sentences aren't cut off from their context.
- "Recursive" tries to split on paragraphs, then lines, then spaces, then characters, so chunks follow natural boundaries.

**Gotchas:**
- `GithubFileLoader(... access_token="...")` hardcodes a personal access token. Read it from an environment variable.
- `Text.py`: if the documents are invalid, the code prints a message but then uses `split_docs`, which was never assigned (`UnboundLocalError`). Return early instead.
- `GitHubLoader.Read_GenAI` builds a vector store but doesn't `return` it.
- `chain_type="stuff"` fails on long pages (context limit). For long text use `map_reduce` or split first.
- `load_summarize_chain` is deprecated.

---

## 9. Embeddings and vector stores

**Idea:** an embedding turns text into a vector so that similar meaning means nearby vectors. A vector store saves vectors and finds the nearest ones to a query.

### 9a. Chroma, persistent, with Gemini embeddings

```python
embedding = GoogleGenerativeAIEmbeddings(model="models/embedding-001")
vectorstore = Chroma.from_documents(split_docs, embedding, persist_directory="./chroma_db")
```

### 9b. FAISS, in memory, built from product records

```python
loan_docs = [Document(page_content=p["description"], metadata=p) for p in loan_products]
vector_store = FAISS.from_documents(loan_docs, embedding_model)
results = vector_store.similarity_search(query, k=2)
for r in results:
    print(r.metadata["name"], r.page_content)
```

`metadata=p` keeps the whole product dict with the vector, so you can read `min_income` etc. after the match.

### 9c. Local embeddings + Chroma without LangChain

```python
model = SentenceTransformer('all-MiniLM-L6-v2')
chroma_client = chromadb.PersistentClient(path="./chroma_store")
collection = chroma_client.get_or_create_collection(name="vector_store")

embedding = model.encode(user_input).tolist()
collection.add(documents=[user_input], embeddings=[embedding], ids=[f"id_{user_input}"])
results = collection.get()
```

**Gotchas:**
- Your repo root has `chroma_db/`, `chroma_db2/`, `chroma_store/`, `chroma_storage/` committed. These are generated data. Add them to `.gitignore`.
- `Text.py` creates `chromadb.PersistentClient(...)` but never uses it, and `Chroma.from_documents` is given a different persistence path style. One of the two is redundant.
- `collection.get()` returns documents and metadata only by default; for vectors use `collection.get(include=["embeddings", "documents"])`. As written, `results["embeddings"]` will be `None` and the `zip` fails.
- `ids=[f"id_{user_input}"]` makes the same input collide on a second click.
- `from langchain.vectorstores import Chroma` is deprecated; use `langchain_chroma` or `langchain_community.vectorstores`.

---

## 10. RAG (retrieval-augmented generation)

```
documents ─► split ─► embed ─► vector store
                                    │
question ─► embed ─► similarity_search(k) ─► top chunks ─► prompt + LLM ─► answer
```

### 10a. PDF Q&A with `RetrievalQA`

```python
vectorstore = Convert_To_Embedding_Gemini(split_docs, "models/embedding-001")
qa_chain = RetrievalQA.from_chain_type(model, chain_type="stuff",
                                       retriever=vectorstore.as_retriever())
answer = qa_chain.invoke("What is the main topic of the document?")
```

### 10b. GitHub repo summariser (manual RAG)

```python
vector_store = GetVectorStore("models/embedding-001", "anvis/ReactLearning", branch="master")
retrieved_docs = vector_store.similarity_search("Summarize the repository structure and key functionalities.", k=5)
context = "\n".join(doc.page_content for doc in retrieved_docs)
response = geminiModel.invoke(context)
```

### 10c. Product recommendation (retrieve, then generate)

1. Extract the user profile with a Pydantic parser (section 6b).
2. `similarity_search` over the loan-product descriptions (section 9b).
3. Fill a recommendation prompt with the profile and the top matches; ask the LLM to pick one and explain.

**Source:** `LC_03-PDF-Read-QnA.PY`, `LC_04-GitHubCodeReviewer.py`, `Agent-AI-AutoLoanAdvisorAgent-Structured-Extraction.py`.
**Gotchas:** 10b sends only the retrieved chunks as the prompt, with no instruction. Wrap it in a template such as "Answer using only this context: ... Question: ...". The `RetrievalQA` chain is deprecated; build `retriever | prompt | llm` instead.

---

## 11. Hugging Face local models

```python
from transformers import pipeline
summarization_pipeline = pipeline("summarization", model="facebook/bart-large-cnn", device=0)
print(summarization_pipeline("...long text...", max_length=100))
```

Wrap a local model so it works inside LangChain:

```python
from langchain_huggingface import HuggingFacePipeline
model = pipeline("text-generation", model="meta-llama/Meta-Llama-3-8B", device=0)
llm = HuggingFacePipeline(pipeline=model)
chain = template | llm
```

- `device=0` = first GPU. Use `device=-1` (or omit it) for CPU.
- Gated models (Llama) need `huggingface-cli login` first.
- `bart-large-cnn` is **extractive-leaning summarisation**; it has an input limit of about 1,024 tokens, so long transcripts must be chunked (your commented-out transcript test hits this).

**Source:** `HF_01_TextSummarizer.py`, `HF_02_LC-TopicExplain.py`.

---

## 12. Agents and tools

**Idea:** an agent is an LLM in a loop (ReAct: *Reason, Act, Observe*). It reads each tool's **name and description**, decides which tool to call, reads the result, and repeats until it can answer.

### 12a. Define a tool

```python
from langchain.tools import Tool
calc_tool = Tool(name="Calculator", func=calculator, description="Performs basic calculations.")
```

The **description is the prompt** the model sees. Vague descriptions give wrong tool choices.

### 12b. Build and run the agent

```python
agent = initialize_agent(tools=[calc_tool, search_tool], llm=geminiModel,
                         agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION, verbose=True)
agent.run("What is 25 * 4?")
```

`verbose=True` prints the Thought / Action / Observation trace; read it when debugging.

### 12c. Prebuilt tool: Wikipedia

```python
api_wrapper = WikipediaAPIWrapper(top_k_results=1, doc_content_chars_max=100)
wiki_tool = WikipediaQueryRun(api_wrapper=api_wrapper)
```

### 12d. Real API tool: weather via Open-Meteo (no key needed)

```python
url = f"https://api.open-meteo.com/v1/forecast?latitude={lat}&longitude={lon}&current=temperature_2m,wind_speed_10m"
data = requests.get(url).json()
```

### 12e. Memory

```python
memory = ConversationBufferMemory(memory_key="chat_history")
agentWithoutTools = initialize_agent(tools=[], llm=geminiModel,
        agent=AgentType.CONVERSATIONAL_REACT_DESCRIPTION, memory=memory, verbose=True)
```

### 12f. Orchestrator: two specialist tools

```python
researcher = Tool(name="Researcher", func=researcher_tool, description="Fetches raw info from web")   # DuckDuckGo
summarizer = Tool(name="Summarizer", func=summarizer_tool, description="Summarizes raw info")          # LLM, 5 sentences
agent = initialize_agent(tools=[researcher, summarizer], llm=llm, agent="zero-shot-react-description")
agent.run("Tell me about agentic AI orchestration")
```

This is the smallest working example of **orchestration**: the agent decides to search first, then summarise. `Tools/basictools.py` has a separate DuckDuckGo search function using `DDGS`.

**Source:** `LC_05-MultiToolAgent.py`, `LC_05-WeatherAgentBasic.py`, `LC_05-AgentandMemory.py`, `LC_06-Agent-Wiki-QnA.PY`, `LC_06-Agent-WriteCode.py`, `AgentOrchestration/Programs/Tools/*`, `Models/LangChainAgent.py` (wrapper around `initialize_agent`).

**Gotchas:**
- `calculator` uses `eval(expression)`. The model controls that string, so it can run arbitrary code. Use `numexpr` or a small AST evaluator.
- `LC_05-WeatherAgentBasic.py`: the Open-Meteo response has no `condition` or `temp_c` keys (those belong to WeatherAPI.com), so the first function raises `KeyError`. Read `data["current"]["temperature_2m"]`. The file also contains a second, pasted program below the `## ----` line that imports `ChatGoogle` (which doesn't exist) and shouldn't run. Also, `ZERO_SHOT_REACT` tools take **one string**, but `get_weather(latitude, longitude)` takes two.
- `LC_06-Agent-WriteCode.py`: `getAgent(..., code_tool, ...)` gets a single `Tool` where a list is expected, and `write_python_code` prints instead of returning, so the agent's observation is `None`.
- `LC_05-AgentandMemory.py` builds `memory` but the first agent doesn't use it; only the commented-out second agent does.
- `ConversationBufferMemory`, `initialize_agent` and `agent.run` are deprecated (Appendix A).

---

## 13. Text-to-SQL

```python
# Common/Database.py
def get_database_connection(server, database, username, password):
    connection_string = (f"mssql+pyodbc://{username}:{password}@{server}/{database}?"
                         "driver=ODBC Driver 17 for SQL Server")
    return SQLDatabase(create_engine(connection_string))

# Models/LCGNaturalSQL.py
query_chain = create_sql_query_chain(llm, db)
response = query_chain.invoke({"question": text})
```

The Streamlit page (`LC-G-NaturalSQL.py`) adds: a model selector in the sidebar, a custom `Chain` class, regex parsing of the output, and `st.dataframe` / `st.code(language="sql")` to display it.

**Gotchas:**
- `Database.py` hardcodes the server name, database and the **`sa` password** in `get_db()`. Read them from environment variables, and use a least-privilege SQL login that is read-only. The model writes the SQL, so it should not connect as `sa`.
- `create_sql_query_chain` returns **only the SQL string**. The UI code searches for `SQLResult:` and `Answer:` sections that this chain doesn't produce (they come from the older `SQLDatabaseChain`), so those regexes will usually not match. Run the generated SQL yourself, or use `QuerySQLDataBaseTool`.
- Always review or restrict generated SQL: allow `SELECT` only.

---

## 14. MCP (Model Context Protocol)

`MCP/Real-Time-Stock-Advisor.py` sketches an advisor:

1. Pull a ticker from the question: first a dictionary lookup with a word-boundary regex, then fall back to the LLM.
2. Call a price tool and a news tool through MCP servers.
3. Put the price and headlines into a prompt and ask the LLM whether to consider buying.

```python
def get_ticker(query):
    ticker = extract_ticker(query)           # fast, free, deterministic
    if ticker:
        return ticker
    return extract_ticker_with_gemini(query) # fallback to the LLM
```

The *try cheap rule first, then the LLM* pattern is worth keeping.

**Gotchas (this file doesn't run as written):**
- `ClientSession(url, key)` is not how the `mcp` client works; a session wraps a transport (stdio, SSE or streamable HTTP) and must be initialised. `langchain-mcp-adapters` with `MultiServerMCPClient` is the pattern; your `Notes-2/MultiServerMCPClient.md` has a working version.
- `price_result` is used but never assigned (the code stores `result`).
- `handle_query` is `async`, but Streamlit calls it without `await` or `asyncio.run`.
- It embeds what look like server API keys / OAuth secrets inline.
- Telling a user whether to buy a stock needs a clear disclaimer.

---

## 15. Streamlit UIs

Building blocks you use:

```python
st.title("...")
text = st.text_input("Enter your query here")
n = st.number_input("Monthly Income (₹)", min_value=10000)
kind = st.selectbox("Employment Type", ["salaried", "self-employed"])
age = st.slider("Age", 18, 65)

with st.form("loan_form"):                       # batch inputs, one submit
    ...
    submitted = st.form_submit_button("Check Eligibility")

with st.sidebar: ...                             # settings panel
with st.spinner("Analyzing your profile..."): ... # waiting indicator
st.success(...); st.error(...); st.warning(...)
st.dataframe(df); st.code(sql, language="sql"); st.json(obj); st.markdown(..., unsafe_allow_html=True)

if "history" not in st.session_state:           # state survives reruns
    st.session_state["history"] = []
```

**Key idea:** Streamlit **re-runs the whole script** on every interaction. Anything that must persist (chat history, a built chain) goes in `st.session_state` or behind `@st.cache_resource`.
Run with: `streamlit run <file>.py`.

**Gotchas:** `02markdownandSessioin.py` appends `"User prompt"` to history on every rerun and never displays it. `Agent-AI-LoanEligibility-st.py` has its import commented out (`check_eligibility`, `explain_decision` are undefined) and `Agentic-AI/LoanEligibilityAssist.py` imports `LoanChain`, which asks for keys with `getpass` at import time. That blocks a web app (no terminal to type in).

---

## 16. Loan advisor mini-project (end to end)

A good example of **deterministic logic + LLM**: the rules decide, the model explains.

| Step | Code | Role |
|------|------|------|
| Rules | `ELIGIBILITY_RULES` + `LoanEligibilityChecker` | Decide eligible / not, collect reasons |
| Products | `loanProducts.py` | Data: name, min income, min score, rate, max amount |
| Extract | `PydanticOutputParser` (section 6b) | Free text to `UserProfile` |
| Match | FAISS similarity search (section 9b) | Pick candidate products |
| Explain | `explain_decision(...)` prompt | Friendly text for the customer |
| UI | Streamlit form (section 15) | Collect input and show result |

```python
def check_eligibility(data):
    if data["income"] < 30000:               return False, "Income too low"
    if data["credit_score"] < 650:           return False, "Credit score below threshold"
    if data["loan_amount"] > data["income"] * 20:
        return False, "Requested loan exceeds income-based limit"
    return True, "Eligible"

def explain_decision(data, result, reason):
    prompt = PromptTemplate.from_template("A customer with income ₹{income}, credit score {credit_score}, ... "
             "The system determined: {result}. Reason: {reason}. Write a friendly explanation for the customer.")
    return llm.invoke(prompt.format(**data, result="Eligible" if result else "Not Eligible", reason=reason))
```

**Why this design:** an LLM should not make the credit decision (it can be inconsistent and can't be audited). Let it write the *explanation* of a decision your code already made.

The three Agent-AI files show the same product at three levels:
1. `Agent-AI-AutoLoanAdvisorAgent.py`: one prompt with all products pasted in.
2. `...Structured-Extraction.py`: extraction, retrieval, then recommendation.
3. `Agent-AI-LoanEligibility.py` and `Agentic-AI/*`: rules as an agent tool or a runnable chain.

**Gotchas:** `LoanChain.py` calls `eligibility_explainer()`, but `eligibility_explainer` is already a `RunnableLambda`, and a `RunnableLambda` isn't callable. Drop the `()`. In `Agent-AI-LoanEligibility.py`, `loan_tool` ignores its `query` and always uses the hardcoded `user_data`; the "agent" only ever evaluates one applicant. `Agentic-AI/Index.md` is a pasted chatbot reply (starts "Thanks for sharing your progress...") rather than your own notes.

---

## 17. Utility: archive Medium posts as Markdown

```python
feed = feedparser.parse(f"https://medium.com/feed/@{username}")
for entry in feed.entries:
    md_content = extract_markdown(entry.link)        # requests + BeautifulSoup + markdownify
    save_to_repo(tag_metadata(entry) + md_content, entry.title)
```

**Gotchas:** `archive_medium(username)` ignores its argument (the URL is hardcoded and the f-string has no placeholder). `extract_markdown` is defined twice. Medium often blocks plain `requests`; the RSS feed only returns the latest items.

---

# Appendix A: Old API to current API

Verify names against your installed versions (`pip show langchain langchain-core langgraph`).

| In your code | Status | Use instead |
|--------------|--------|-------------|
| `from langchain.prompts import PromptTemplate` | moved | `from langchain_core.prompts import PromptTemplate` |
| `LLMChain(llm=..., prompt=...)` | deprecated | `prompt \| llm \| StrOutputParser()` |
| `SimpleSequentialChain`, `SequentialChain` | deprecated | pipe runnables with `\|` |
| `chain.run(...)`, `agent.run(...)` | deprecated | `.invoke(...)` |
| `llm(messages)` (calling the model directly) | deprecated | `llm.invoke(messages)` |
| `initialize_agent`, `AgentType.*` | deprecated | LangGraph `create_react_agent` or `langchain.agents.create_agent` |
| `ConversationBufferMemory` | deprecated | a LangGraph checkpointer, or `RunnableWithMessageHistory` |
| `from langchain.vectorstores import Chroma` | moved | `langchain_chroma.Chroma` |
| `from langchain.embeddings import GoogleGenerativeAIEmbeddings` | moved | `from langchain_google_genai import GoogleGenerativeAIEmbeddings` |
| `RetrievalQA.from_chain_type` | deprecated | `retriever \| prompt \| llm` |
| `load_summarize_chain` | deprecated | prompt + LCEL (map-reduce by hand or LangGraph) |
| `StructuredOutputParser`, `PydanticOutputParser` | works, older | `llm.with_structured_output(Model)` |
| `from langchain.text_splitter import ...` | moved | `from langchain_text_splitters import RecursiveCharacterTextSplitter` |
| `from langchain.utilities import DuckDuckGoSearchAPIWrapper` | moved | `langchain_community.utilities` |
| `langchain.chat_models.ChatGoogle` | not a real class | `ChatGoogleGenerativeAI` from `langchain_google_genai` |
| `google.generativeai` | being replaced | `google-genai` (`from google import genai`) |

---

# Appendix B: Bugs and gotchas by file

| File | Problem |
|------|---------|
| `Common/Config.py`, `Agentic-AI/LoanChain.py`, `AgentOrchestration/.../orchestrator.py`, `MCP/Real-Time-Stock-Advisor.py` | Secrets hardcoded; key text used as the `getpass` prompt |
| `Common/Database.py` | Server, database and `sa` password hardcoded |
| `Models/GitHubLoader.py` | Hardcoded GitHub token; `Read_GenAI` returns nothing |
| `Models/Text.py` | `split_docs` unbound when input is invalid; unused Chroma client; deprecated imports |
| `Models/llm.py` | Methods lack `self` / `@staticmethod`; `ChatModel` import is wrong; duplicate model helper |
| `Agentic-AI/LoanChain.py` | `eligibility_explainer()` is a call on a non-callable; `getpass` at import |
| `Agentic-AI/test.py` | `from Common import config` (lowercase, module is `Config`); 27-byte stub |
| `Agent-AI-...Structured-Extraction.py` | `loan_products` never imported; wrong import for embeddings |
| `Agent-AI-LoanEligibility.py` | `loan_tool` ignores its input |
| `Agent-AI-LoanEligibility-st.py` | Import commented out, so functions undefined |
| `LC_05-WeatherAgentBasic.py` | Wrong response keys for Open-Meteo; 2-arg tool; second pasted program below `## ---` |
| `LC_05-MultiToolAgent.py` | `eval()` on model-controlled text |
| `LC_06-Agent-WriteCode.py` | Single `Tool` passed instead of a list; tool returns `None` |
| `LC_07-PromptChaining.py` | "Not a calendar event" message is in the wrong branch |
| `LC-G-NaturalSQL.py` | Regexes expect sections `create_sql_query_chain` doesn't return |
| `Langchain/Test/SimpleChainResuableClass.py` | Abstract `Chain` not implemented |
| `Langchain/Test/SimpleChainWithoutClass.py` | `Runnable`s passed to `SimpleSequentialChain` |
| `Langchain/SimpleSequentialChain.py` | Windows-only `sys.path` hack |
| `MCP/Real-Time-Stock-Advisor.py` | Invalid `ClientSession` usage; undefined `price_result`; async not awaited |
| `Text-To-Vector.py` | `get()` doesn't return embeddings by default; duplicate ids |
| `HF_01_TextSummarizer.py` | Prints "HEY YA"; huge commented-out transcript; BART input limit |
| `MediumToGIT/download.py` | `username` ignored; duplicate function |
| `Main/cmds.txt` and `../../cmds.txt` | Contain tokens and a plain-text password (rotate and delete) |

---

# Appendix C: File to concept index (all 52 `.py` files)

| File | Concept section |
|------|-----------------|
| `LangchainConcepts/RunnableSequence.py` | 4 |
| `Main/Agent-AI-AutoLoanAdvisorAgent.py` | 16 |
| `Main/Agent-AI-AutoLoanAdvisorAgent-Structured-Extraction.py` | 6, 9, 10, 16 |
| `Main/Agent-AI-LoanEligibility.py` | 12, 16 |
| `Main/Agent-AI-LoanEligibility-st.py` | 15, 16 |
| `Main/Agentic-AI/LoanAssist/Eligibility.py` | 4, 16 |
| `Main/Agentic-AI/LoanChain.py` | 4, 16 |
| `Main/Agentic-AI/LoanEligibilityAssist.py` | 15, 16 |
| `Main/Agentic-AI/test.py` | stub |
| `Main/AgentOrchestration/Programs/Tools/basictools.py` | 12 |
| `Main/AgentOrchestration/Programs/Tools/orchestrator.py` | 12 |
| `Main/Common/Config.py` | 0 |
| `Main/Common/Database.py` | 13 |
| `Main/G-Gemini-Recipe.py` | 1, 6 |
| `Main/G-LC-Gemini-TopicExplainer.py` | 3 |
| `Main/G-LC-GeminiAstronomer.py` | 3, 15 |
| `Main/G-LC-GeminiAstronomer2.py` | 3 |
| `Main/G-LC-GeminiChat.py` | 3, 15 |
| `Main/HF_01_TextSummarizer.py` | 11 |
| `Main/HF_02_LC-TopicExplain.py` | 11 |
| `Main/LC-G-NaturalSQL.py` | 13, 15 |
| `Main/LC-SimpleSqChain.py` | 5 |
| `Main/LC_00-Test.py` | 1 (API + LLM sketch) |
| `Main/LC_00-Test2.py` | 6 |
| `Main/LC_00-WriteCode.py` | 3 |
| `Main/LC_01-Basic-TranslatornGrammerCheck.py` | 2, 3 |
| `Main/LC_02-TextSummarizer-WebLoader.py` | 8 |
| `Main/LC_03-PDF-Read-QnA.PY` | 10 |
| `Main/LC_04-GitHubCodeReviewer.py` | 10 |
| `Main/LC_05-AgentandMemory.py` | 12 |
| `Main/LC_05-MultiToolAgent.py` | 12 |
| `Main/LC_05-WeatherAgentBasic.py` | 12 |
| `Main/LC_06-Agent-Wiki-QnA.PY` | 12 |
| `Main/LC_06-Agent-WriteCode.py` | 12 |
| `Main/LC_07-PromptChaining.py` | 6, 7 |
| `Main/Langchain/SimpleSequentialChain.py` | 5 |
| `Main/Langchain/Test/SimpleChainResuableClass.py` | 5 |
| `Main/Langchain/Test/SimpleChainWithoutClass.py` | 5 |
| `Main/MCP/Real-Time-Stock-Advisor.py` | 14 |
| `Main/Models/GitHubLoader.py` | 8, 10 |
| `Main/Models/LCGNaturalSQL.py` | 13 |
| `Main/Models/LangChainAgent.py` | 12 |
| `Main/Models/PDFReader.py` | 8, 10 |
| `Main/Models/Prompts/Gemini.py` | 2 |
| `Main/Models/Text.py` | 8, 9 |
| `Main/Models/URLLoader.py` | 8 |
| `Main/Models/llm.py` | 1 |
| `Main/Streamlit/01basic.py` | 15 |
| `Main/Streamlit/02markdownandSessioin.py` | 15 |
| `Main/Text-To-Vector.py` | 9, 15 |
| `Main/loanProducts.py` | 16 |
| `MediumToGIT/download.py` | 17 |
