# **AI Funding Intelligence — n8n Workflow**

While working at my previous job, my team automated data collection about startup funding rounds from multiple online sources. 

I was curious to see whether I could achieve comparable results with n8n. I wanted to have more control over the pipeline itself to start collecting another type of entities, change the validation criteria, the sources, experiment with a different model or route the data differently.

I also added some elements that were not present in the previous workflow.

## **What the workflow does**

* Collects news from several RSS feeds.  
* Identifies newly announced funding rounds and filters out irrelevant news, historical references, intentions, etc.  
* Researches missing or conflicting information using an AI agent with access to web search, page retrieval and database lookup tools.  
* Extracts structured data about companies, funding rounds and participating investors.  
* Matches companies and investors against existing database entities.  
* Validates the extracted data against the actual sources.  
* Stores accepted records in the database and sends problematic cases for manual review.

## **Some architectural decisions**

Not everything here is agentic. Some things just need to be deterministic. I essentially copied the architecture and deicsions from our previously implemented pipeline.

| Decision | Reasoning |
| ----- | ----- |
| Separate research and extraction | Finding information and formatting are two different tasks. |
| Deterministic entity resolution first | If an entity can be reliably identified by its domain or other identity attributes, there is no need to involve an LLM. |
| Source-specific evidence | The fact that an LLM provides a source and a quote doesn't necessarily mean that the quote exists in that particular source. |
| Two layers of validation | I use both deterministic and LLM validation depending on the task. |
| Manual review | Currently, I haven't figured out a reliable way to completely bypass humans. |
| Database-backed processing state | Tracking failed executions not to miss anything. |

I used JavaScript for more complex deterministic logic and PostgreSQL for data persistence and processing state management. n8n itself is primarily used as an orchestration layer.

## **Evaluation**

I want to compare this workflow with the custom-engineered solution we previously developed at Unicorn Nest.

With the previous solution, we managed to achieve:

* 92% field-level extraction accuracy at launch.  
* A 4x increase in the number of funding rounds collected.  
* A reduction in research cost per entity from \$1 to \$0.20.

These are the results of the previous implementation, not this particular n8n workflow.

Apart from comparing the accuracy, completeness, and speed, I'm also interested in comparing how much effort it takes to maintain and amend them.

For instance:

* How much time does it take to introduce a new entity type?  
* How easy is it to experiment with another model or research source?  
* Which changes can be done without involving engineers?

Even if the n8n solution turns out to be slightly more expensive in terms of processing costs, it might still be more beneficial when the workflow needs to be frequently adjusted (by non-engineers and even by engineers in some cases).

A direct comparative evaluation is yet to be completed.

## **Other possible applications**

Although I initially built this workflow for my own needs related to VC data, I think a similar architecture can be used for a number of other research tasks:

* Competitive intelligence.  
* Monitoring regulatory changes.  
* Tracking scientific and technological developments.  
* Industry-specific market intelligence.  
* Monitoring acquisitions and commercial partnerships.

The core problem is essentially the same: how to transform large amounts of unstructured online information into structured data that can be trusted and used further.

## **Current limitations**

There are still a few things I'd like to improve and expand:

* Deduplication of the same funding round reported by different sources.  
* More comprehensive evaluation of the semantic validator, particularly false positives and false negatives.  
* Testing of recovery mechanisms under different failure scenarios.  
* Simplification of the setup so that the workflow can be reused by other people — potentially adapted for other people's needs.

## **Setup**

To run it, you'll need:

* An n8n instance.  
* OpenAI and Exa API credentials.  
* A PostgreSQL database, including functions for processing claims, retries and persistence.  
* Company and investor lookup sub-workflows.

The database functions and lookup dependencies are not included in the current export. For now, the workflow is primarily intended as an architectural reference rather than a ready-to-use template.

## **Development**

I built this workflow with AI-assisted coding, applying much of what I've learned over the past few years working on AI data pipelines, particularly regarding data quality, entity resolution, evaluation and validation. However, I can explain all this code :)