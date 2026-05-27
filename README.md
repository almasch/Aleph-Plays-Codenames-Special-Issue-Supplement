# Aleph plays Codenames - Supplement
Supplementary material for the MLJ Special Issue of 'A Test Environment for Flexible Semantic  Grouping: Comparing ILP, LLMs and Human Performance in the Game Codenames'. Provides the used prompts, all collected data, and demographic data.

## Collected Data
The data collected for the experiment is provided in [data.json](data.json).
The table below describes all recorded data fields.


| Key                  | Description                                          |
|----------------------|------------------------------------------------------|
| _id                  | Unique DB key                                        |
| user_key             | id of agent user who solved the game board           |
| spymaster            | id of spymaster user who gave the hint e.g. "human1" |
| solution_word        | Word used by spymaster as hint                       |
| solution_number      | Number used by spymaster how often hint should match |
| words                | List of all words used on game board                 |
| guesses              | List of words the agent selected for given hint      |
| friends              | List of words in group Friends/own Agents            |
| enemies              | List of words in group Enemy                         |
| innocents            | List of words in group Innocents                     |
| killer               | The Killer word                                      |
| seed_id              | The id of played game board                          |
| guesses_in_friends   | Number of correct found words                        |
| guesses_in_enemies   | Number of wrong marked words in enemies              |
| guesses_in_innocents | Number of wrong marked words in innocents            |
| guesses_in_killer    | Number of wrong marked words in killer (0 or 1)      |
| precision            | Calculated precision                                 |

## LLM Prompts

For the experiment setup we used 
The file [LLM_Prompt_Original_DE.txt](LLM/prompts/prompt_original_de.txt) contains the prompts used in the original Aleph plays Codenames.

There is also a file [LLM_Prompt_Original_EN.txt](LLM/prompts/prompt_tranlation_en.txt) for your convenience containing the English translation.  Translated with DeepL.com (free version).

## LLM Codename Knowledge about rules
Both LLMs were ask to provide information about the Codenames rules. Both LLMs were able to provide proper information about the rules.
* [ChatGPT 4o](LLM/control-question/chatgpt_o4_original_de.md) 
* [Llama 3 8B Instruct](LLM/control-question/llama3_8b_instruct_original_de.md)
## Demographic Data
There are two groups of peaple involved in the evaluation process. The group of Spymasters and the Agents.

### Spymaster
The Spymasters are the group of persons who provided the human hints for the used game boards.

|Age distribution  | Codenames Rules |
|------------------|-----------------|
|![Age distribution of Spymasters](images/age-spymaster.png) |![Codenames Rules Spymasters](images/played-spymaster.png) |


## Agents
The Agents solved given gameboards from ILP, LLM and humans.

|Age distribution  | Codenames Rules |
|------------------|-----------------|
![Age distribution of Agents](images/age-agents.png) |![Codenames Rules Agents](images/played-agent.png) |

