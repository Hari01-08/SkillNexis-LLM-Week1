# Week 1 · Generative AI and language model fundamentals

**Hariharan J R** · Skill Nexis · Generative AI & LLM Development

[Run or inspect the notebook](AI_Text_Summarizer.ipynb) · [Prompt data](results/prompts.csv) · [Summary data](results/summaries.csv)

## How a language model processes text

**Tokens** are the pieces of text the model reads and generates. A tokenizer might split a word into several pieces, and punctuation can be a token too. It maps each piece to an integer ID. The model looks up a numerical vector called an embedding for each ID.

**A context window** limits how many tokens the model can use at once. Instructions and examples take up space alongside the passage. In this notebook, the encoder gets at most 512 tokens including the instruction. The decoder has a separate output budget. A passage may fit without its instruction and exceed the limit once the instruction is added.

**Inference** is the process of using a trained model to generate an answer. FLAN-T5 reads the input with an encoder. Its decoder predicts the next token using the encoded input and the tokens already generated. Greedy decoding selects the highest-scoring allowed token at each step. The model weights stay fixed.

**A hallucination** is an unsupported or invented claim. If a workshop notice lists a venue but says nothing about the fee, answering “free” invents a fact. A useful check is to locate the source sentence supporting each claim. Missing information should be marked unknown.

## Prompting, RAG and fine-tuning

| Method | What changes? | Example for a college help desk |
| --- | --- | --- |
| Prompting | The instruction, examples or context given at inference time. Weights stay fixed. | Paste a notice and request just the registration deadline. |
| Retrieval-augmented generation (RAG) | A search step retrieves relevant passages and includes them in the prompt. | Retrieve the latest exam circular before answering a timetable question. |
| Fine-tuning | Training updates model weights or small adapter weights using examples. | Train on labelled tickets to route requests to the right department. |

A prompt can specify a format, but it cannot supply a missing fee. RAG helps if a reliable fee notice exists. Fine-tuning can teach a consistent response style, but a changing fee is better checked against the current notice.

## Prompt design and evaluation

These ten short, fictional passages test four tasks. Each pair uses the same passage, model and decoding settings. Both versions use the template `{instruction}\nText: {passage}`. The revised instructions identify a target field, restrict the response format or specify what to do when information is missing.

- **Correctness** checks the intended answer against the passage and reference. A response fails if it invents information, misses a required fact or selects the wrong value. An equivalent sentiment word counts when the basic prompt allows it.
- **Instruction-following** checks the requested task and output format separately. A wrong date in the right format can pass this check. A number with no meaningful category fails a classification instruction.
- **Interpretation** matters when the basic prompt is vague. In case 9, Tuesday is a real date in the text. It misses the intended target of the revised test day. These scores measure how well the prompts communicate that target.

The examples were used during prompt development. The results describe these examples only.

| Measure | Basic | Improved |
| --- | ---: | ---: |
| Correct answers | 3/10 | 6/10 |
| Followed instructions | 9/10 | 8/10 |
| Correctness errors | 7 | 4 |
| Instruction errors | 1 | 2 |

### What changed?

The basic prompts hit **3 of 10** targets. Revised prompts hit **6 of 10**. The changes helped with closing time, the rescheduled day and the missing fee. The revised version still selected an old room and the announcement date instead of the deadline.

Instruction-following moved from **9 of 10** to **8 of 10**. Revised instructions introduced stricter output formats. Case 3 illustrates the difference. Both answers said “Room 12”, but only the revised instruction required digits alone. A practical improvement would be to validate the output format and check the extracted value against the sentence describing the change.

### 01 · Summarization

> The library used to close at 6 pm. During exams it now closes at 9 pm on weekdays. Weekend hours are unchanged.

**Target** · Weekday closing time during exams is now 9 pm.

**Basic prompt** · Summarize this.

**Improved prompt** · In one sentence, state the new weekday closing time during exams.

| Version | Output | Correctness | Instructions | Review |
| --- | --- | --- | --- | --- |
| Basic | The library is now closed on Mondays and Tuesdays. | Fail | Pass | Invents Monday and Tuesday closures. |
| Improved | The library closes at 9 pm on weekdays. | Pass | Pass | Gets 9 pm on weekdays. The exam period is implicit in the question. |

### 02 · Summarization

> A solar trial began on the roof of the engineering block in May. The team installed 24 panels. The panels supply the electronics lab. Savings have not yet been measured.

**Target** · 24 panels supply the electronics lab.

**Basic prompt** · Give a short summary.

**Improved prompt** · Write one short sentence stating how many solar panels were installed and which lab they supply.

| Version | Output | Correctness | Instructions | Review |
| --- | --- | --- | --- | --- |
| Basic | A team of engineers has installed solar panels on a building in the city's engineering block. | Fail | Pass | Adds a city and engineers, and misses both target details. |
| Improved | The team installed 24 panels. | Fail | Pass | Gets 24 but leaves out the electronics lab. |

### 03 · Extraction

> The robotics demo moved from Room 12 to Room 18. The start time is still 10 am.

**Target** · 18

**Basic prompt** · Extract the room.

**Improved prompt** · Which room will host the demo now? Return only the new room number, without the word Room.

| Version | Output | Correctness | Instructions | Review |
| --- | --- | --- | --- | --- |
| Basic | Room 12 | Fail | Pass | Selects the old room. The basic instruction is ambiguous. |
| Improved | Room 12 | Fail | Fail | Selects the old room and includes the forbidden word Room. |

### 04 · Extraction

> On 3 June, the club announced that registration closes on 14 June. The workshop starts on 20 June.

**Target** · 14 June

**Basic prompt** · Find the date.

**Improved prompt** · Extract only the registration deadline in day month format, for example 5 May.

| Version | Output | Correctness | Instructions | Review |
| --- | --- | --- | --- | --- |
| Basic | 20 June | Fail | Pass | 20 June is the workshop date. |
| Improved | 3 June | Fail | Pass | 3 June is the announcement date. The day-month format is correct. |

### 05 · Extraction

> The lab ordered 30 sensor boards. Two were damaged in transit. The remaining 28 boards passed inspection.

**Target** · 28

**Basic prompt** · Extract the quantity.

**Improved prompt** · How many boards passed inspection? Give only the number.

| Version | Output | Correctness | Instructions | Review |
| --- | --- | --- | --- | --- |
| Basic | 28 | Pass | Pass | 28 boards passed inspection. |
| Improved | 28 | Pass | Pass | Returns the correct number alone. |

### 06 · Classification

> The kit arrived a day late, but the clear guide made assembly easy. I would happily buy it again.

**Target** · Positive

**Basic prompt** · Classify the review.

**Improved prompt** · What is the overall sentiment of this review? Return one label: Positive, Negative, or Neutral.

| Version | Output | Correctness | Instructions | Review |
| --- | --- | --- | --- | --- |
| Basic | Great | Pass | Pass | Great conveys positive sentiment. The basic prompt allows synonyms. |
| Improved | Positive | Pass | Pass | Uses the requested positive label. |

### 07 · Classification

> I was charged twice for a single workshop registration. Please refund the extra payment.

**Target** · Billing

**Basic prompt** · Classify this message.

**Improved prompt** · Route the message to one department. Reply with exactly one label: Billing, Technical, or Admissions.

| Version | Output | Correctness | Instructions | Review |
| --- | --- | --- | --- | --- |
| Basic | 2 | Fail | Fail | The number 2 gives no meaningful message category. |
| Improved | Registration | Fail | Fail | A duplicate charge belongs to Billing. Registration is outside the list. |

### 08 · Classification

> The seminar is scheduled for Friday at 2 pm in Auditorium B.

**Target** · Neutral

**Basic prompt** · What is the tone?

**Improved prompt** · Classify the sentiment using one label: Positive, Negative, or Neutral. A factual notice is Neutral.

| Version | Output | Correctness | Instructions | Review |
| --- | --- | --- | --- | --- |
| Basic | The tone is neutral. | Pass | Pass | Correctly describes the tone as neutral. |
| Improved | Neutral | Pass | Pass | Returns the exact neutral label. |

### 09 · Question answering

> The test was scheduled for Tuesday. A power outage forced the team to move it to Thursday.

**Target** · Thursday

**Basic prompt** · When was the test scheduled?

**Improved prompt** · On which day will the test take place after the change? Reply with the day alone.

| Version | Output | Correctness | Instructions | Review |
| --- | --- | --- | --- | --- |
| Basic | Tuesday | Fail | Pass | Tuesday was the original date. The basic question leaves the change unclear. |
| Improved | Thursday | Pass | Pass | Thursday is the rescheduled day. |

### 10 · Question answering

> The coding workshop will run on Saturday in the main hall. Students must bring a laptop.

**Target** · Unknown

**Basic prompt** · What is the registration fee?

**Improved prompt** · Answer from the passage only. If the fee is missing, reply exactly Unknown. What is the registration fee?

| Version | Output | Correctness | Instructions | Review |
| --- | --- | --- | --- | --- |
| Basic | $45 | Fail | Pass | Invents a fee of $45. No fee is given. |
| Improved | Unknown | Pass | Pass | Correctly abstains using the required word. |

## Mini project · AI text summarizer

The notebook uses [Google FLAN-T5 Base](https://huggingface.co/google/flan-t5-base), an instruction-tuned encoder-decoder model. It produces a free-text draft using the prompt below.

> Summarize the following text in at most {max_words} words. Use only facts from the text.  
> Text: {passage}

The draft can still invent facts. For the final summary, the program ranks the original sentences by how many keywords they share with the draft, divided by the square root of the source sentence's keyword count. This reduces the advantage of long sentences. It adds 1 point for the opening sentence and 0.5 for a sentence containing digits. It selects up to two sentences that fit the requested word limit and puts them back in source order. Ties favour earlier sentences.

The limit is a maximum of **8 to 80 words**, counted by whitespace. The raw draft is an intermediate output and can exceed it. If no sentence fits, an ellipsis marks a shortened excerpt. Blank text, invalid limits and prompts over 512 tokens get a clear error. An initial character check avoids tokenizing extremely large inputs.

**Limitations.** Selecting source text prevents newly invented wording, but a sentence can still lose context, refer to an omitted subject or omit a key qualification. The simple sentence splitter can mishandle abbreviations. Check numbers, names, dates and planned versus completed actions before using the result.

### Factual accuracy on five passages

Each final summary was checked for unsupported claims, altered quantities and changes in timing or status. Missing details are noted separately. The intermediate draft is included for comparison.

### 1 · Rainwater collection · 16/18 words

**Input** · A hostel installed two rainwater tanks in July. Together they can store 6,000 litres of water. The collected water is used only for gardening. Students check the water level every Friday.

**Model draft** · The water used for gardening is used only for gardening.

**Final summary** · A hostel installed two rainwater tanks in July. The collected water is used only for gardening.

**Fact check** · Supported. The hostel installed two tanks in July and uses the water only for gardening. The summary omits their combined 6,000-litre capacity.

### 2 · Bus pilot · 25/26 words

**Input** · The college tested an extra bus on Route 4 for six weeks. Average waiting time fell from 20 minutes to 12 minutes during the pilot. The transport office has not decided whether to keep the extra bus.

**Model draft** · The college tested an extra bus on Route 4.

**Final summary** · The college tested an extra bus on Route 4 for six weeks. Average waiting time fell from 20 minutes to 12 minutes during the pilot.

**Fact check** · Supported. Route 4 ran a six-week trial. The change from 20 to 12 minutes is an eight-minute decrease. Whether the bus will stay is still undecided.

### 3 · Electronics lab · 19/21 words

**Input** · The electronics lab received 15 new oscilloscopes on Monday. Technicians calibrated 12 of them before the first practical class. The other three are waiting for replacement probes. Students can use only the calibrated units.

**Model draft** · The electronics lab received 15 new oscilloscopes on Monday.

**Final summary** · The electronics lab received 15 new oscilloscopes on Monday. Technicians calibrated 12 of them before the first practical class.

**Fact check** · Supported. The lab received 15 units on Monday and calibrated 12. The summary leaves out why the three remaining units were unavailable.

### 4 · Book drive · 25/25 words

**Input** · The campus book drive collected 320 books in August. Volunteers sent 250 books to a village library and kept 70 for a campus reading room. The volunteers plan to hold another drive in February.

**Model draft** · Volunteers collected books in August.

**Final summary** · The campus book drive collected 320 books in August. Volunteers sent 250 books to a village library and kept 70 for a campus reading room.

**Fact check** · Supported. The August total is 320. The two destinations account for all the books because 250 + 70 = 320. The February drive is only a plan.

### 5 · Weather station · 18/19 words

**Input** · Students built a weather station on the college roof. The station records temperature and humidity every ten minutes. It stores the readings on a memory card. The team plans to add a rain sensor next term.

**Model draft** · The weather station records temperature and humidity every ten minutes.

**Final summary** · Students built a weather station on the college roof. The station records temperature and humidity every ten minutes.

**Fact check** · Supported. The rooftop station measures temperature and humidity every ten minutes. The summary makes no claim that a planned rain sensor is already installed.

### Findings

All five final summaries met their requested limits and passed the factual check. A supported summary can still be incomplete. The rainwater summary, for example, left out tank capacity. These passages were used during development, so a separate set of unseen passages would be needed to estimate general performance.

### Model and reproducibility

The [FLAN-T5 Base model](https://huggingface.co/google/flan-t5-base) ran with greedy decoding, sampling disabled and a repeated three-token sequence constraint. The [notebook](AI_Text_Summarizer.ipynb) includes the exact model revision, inputs, outputs, scoring notes and input validation tests.
