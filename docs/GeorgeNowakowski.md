<style>
@import url("https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:ital,wght@0,400;0,600;1,400&display=swap");

[role="main"],
[role="main"] h1, [role="main"] h2, [role="main"] h3 {
  font-family: "IBM Plex Sans", Arial, sans-serif;
}
[role="main"] { font-size: .95rem; line-height: 1.5; }

/* Outline button that swaps to filled on hover */
.pdf-btn {
  display: inline-block;
  margin: .75rem 0 .25rem;
  padding: .45rem 1.1rem;
  border: 1px solid #222;
  border-radius: 0;
  background: transparent;
  color: #222 !important;
  text-decoration: none !important;
  transition: background-color .15s, color .15s;
}
.pdf-btn:hover,
.pdf-btn:focus-visible {
  background: #4582ec;  /* same blue as the nav bar */
  border-color: #4582ec;
  color: #fff !important;
}

/* Resume section headings: small, bold, all caps */
[role="main"] h2 {
  font-size: 1rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: .05em;
  margin: 1.75rem 0 .5rem;
  padding-bottom: .25rem;
  border-bottom: 1px solid #dcdfe4;
}
</style>


# George Nowakowski  
Bridgewater, NJ  \|  gnowakowski[@gmail.com](mailto:youremail@gmail.com) \|  (908) 419‑2571 \| [linkedin](https://linkedin.com/in/georgenowakowski) \|  [github](https://github.com/intellectcubed)

[Download this resume as a PDF](files/GeorgeNowakowski.pdf){ .pdf-btn download="GeorgeNowakowski.pdf" }

## PROFESSIONAL SUMMARY  { data-toc-label="Professional Summary" }
Senior software engineer with 15+ years building high-scale distributed systems in Java and Python, from low-latency FX/ETF trading platforms to Audible’s royalty and financial-reporting engine and Amazon SageMaker’s ML-platform infrastructure. Now focused on enterprise AI engineering: LLM-powered automation, prompt evaluation built to run reliably in production. AWS Certified Solutions Architect and Generative AI Developer.

## SKILLS  { data-toc-label="Skills" }

**Languages:** Python, Java, JavaScript/TypeScript, SQL, Bash  
**LLM & AI Frameworks:** OpenAI API, Anthropic API, LangChain, LangGraph, Hugging Face Transformers  
**Cloud & Infrastructure:** AWS (Lambda, API Gateway, DynamoDB, RDS, S3, VPC, IAM, CloudWatch, CloudFront, Step Functions, SNS/SQS, Route 53), Docker, Terraform, CDK, Terraform  
**Prompt Engineering:** Few-shot prompting, chain-of-thought, structured outputs, system prompt design, prompt evaluation  
**RAG & Retrieval:** Pinecone, Weaviate, Chroma, PGVector, FAISS, embedding models, chunking strategies  
**Evaluation & Testing:** LLM-as-judge, custom eval harnesses, regression testing, A/B testing, hallucination detection  
**Infrastructure & DevOps:** Docker, AWS (Bedrock, SageMaker, Lambda), GitHub Actions, Terraform  
**Data & Pipelines:** Apache Airflow, Snowflake, Airtable, Redis, PostgreSQL  
**Monitoring & Observability:** Datadog, Custom logging frameworks

## PROFESSIONAL EXPERIENCE { data-toc-label="Professional Experience" }

**THE WALT DISNEY COMPANY** \| Remote  
***AI Engineer***                                      						<span class="float-right">Feb 2026 – Present</span>  
Engineered core capabilities of DocIntel, an AI-assisted document-intelligence platform that automates enterprise contract review, cutting multi-hour reviews to minutes with governed human review. Stack: Next.js coordinator, Go extraction worker, Docker and Terraform.

**Accomplishments**

* Developed an internal prompt-refinement workbench for iteratively testing and tuning AI extraction prompts against live contract text, cutting the modify-and-test cycle by 70-80%.  
* Built an AWS-native pipeline that receives documents directly from DocuSign, replacing manual downloads and saving hours of tedious ingestion work.  
* Built bulk batch processing for DocIntel, replacing one-at-a-time uploads, with throttled concurrent extractions and retries for failed ones.  
* Built a Snowflake integration layer that delivers completed contracts to Coupa and Airtable for downstream ETL.

**AMAZON** \| New York, NY  
***Software Development Engineer***         								 <span class="float-right">May 2024 \- Nov 2025</span>

At Amazon, I worked on Amazon SageMaker Unified Studio, customizing it to make DataCentral, Amazon’s internal data catalog, available to teams across the company. DataCentral holds terabytes of data. Users could search and discover datasets, read their metadata, and request subscriptions. Some requests were approved automatically, and others by the dataset owners. Subscribed datasets could then be used directly by AWS services such as Athena and Redshift. Owners could also offer different views of a dataset, which restrict access to certain columns and rows.

**Accomplishments**

* Built a metadata-sync service that brings hundreds of thousands of corporate-warehouse datasets into SageMaker Unified Studio, giving data scientists governed access to discoverable data without leaving the workspace.  
* Wrote AWS CDK templates that let analysts and data scientists provision Athena, Redshift, and EMR/Spark compute themselves. This cut setup time from two to three days to about fifteen minutes and removed a recurring platform-team ticket.  
* As a member of the Security & Infrastructure “Away Team,” built a service that keeps AWS security groups in sync with IAM Identity Center groups, enabling federated, SAML-based access control across Studio compute platforms.  
* Mentored a junior engineer who built an EventBridge-based subscription handler connecting SageMaker to DataCentral, from subscription request through asynchronous approval reconciliation.

**AUDIBLE (AN AMAZON COMPANY)** \| Newark, NJ  
***Software Development Engineer***         								 <span class="float-right">Nov 2012 \- May 2024</span>

Worked across the royalty calculation and reporting platform, the ACX creator earnings system, and the Innovation Team’s product features. In royalties, I helped move a batch pipeline to parallel processing and selected JasperReports so that clients and business teams could build and change their own reports. On ACX, I designed the earnings-statement system that tens of thousands of independent audiobook creators use. On the Innovation Team, I built an achievement badge system and a location-based audiobook feature, both shipped to Audible customers.

**Accomplishments**

* **Royalty reporting:** selected and integrated JasperReports in place of static Excel exports. This allowed custom report types for each client, which was especially valuable for international providers, and let business stakeholders change report templates without an engineering request.  
* **Batch processing:** re-architected the royalty-reporting batch pipeline from one-transaction-at-a-time processing to massively parallel processing, using Java, Spring Boot, PostgreSQL and EMR. This cut batch run time by 90%, and the same approach was later extended to listening-stats processing.  
* **Storage costs:** reduced royalty-platform S3 storage costs by 80% through a data archival strategy.  
* **ACX earnings statements:** designed and built the system that presents royalty data to tens of thousands of independent audiobook creators.  
* **Achievement badges:** built the in-app badge system, including a “Collector” badge aimed at top-tier users. It shipped to millions of Audible users. Internal studies predicted about a 29% engagement increase from the Collector badge.  
* **Audible Places:** built a feature that pairs location-aware narration on historical landmarks with curated audiobook recommendations. It reached nearly 10,000 customers in major US cities at launch.

## PROJECTS  { data-toc-label="Projects" }

**EMS Rescue Squad Scheduling Chatbot**. <span class="float-right">2026</span>  
[**Chatbot github**](https://github.com/intellectcubed/CollaborativeAIChatbot)  **[Chatbot Test Workbench](https://github.com/intellectcubed/CollaborativeChatbotTestBench)**  
Designed and developed an AI-assisted scheduling assistant for a volunteer emergency-services group. It reads informal chat messages about shift coverage and updates a shared calendar safely. Language models interpret the messages, and deterministic code handles dates, shift rules and calendar checks. I also built a tracing and testing workbench that replays messages, runs automated conversations, and scores prompt changes against labelled examples.

* Filters personal information with a local PII filter before any message is stored, queued, or sent to a model. Call details are never sent to a model.  
* Splits each message into two model steps: a cheap yes/no check for whether it is a schedule change, then a structured interpretation. Code checks every command against the calendar before applying it.  
* Escalates to a stronger model once when confidence is below 0.9. Lower-confidence results go to a person: the chat is asked to confirm, or the admin is alerted.  
* Built a tracing tool that records every step of every message, with inputs, outputs, token counts and cost. It makes each decision readable after the fact.  
* Scores prompt changes against a labelled set drawn from historical chat, and compares the old and new prompts side by side before a change is accepted.  
* Built an automated tester: a second model plays chat members toward a goal, and a judge commits its checks before the run and gives each verdict with its evidence.

## CERTIFICATIONS { data-toc-label="Certifications" }


* *AWS Certified Generative AI Developer – Professional (Beta) — AP1-C01* <span class="float-right">December 2025</span> 
* *AWS Certified AI Practitioner — AIF-C01* <span class="float-right">December 2025  
* *AWS Certified Solutions Architect – Associate — SAA-C03* <span class="float-right">October 2025</span>

## LEADERSHIP AND COMMUNITY SERVICE { data-toc-label="Leadership and Community Service" }

***EMT & Chief, Martinsville Rescue Squad** — 2014 – Present (Chief since 2022\) Lead 60 volunteers supporting 1,200+ emergency calls annually while improving training coverage and operational readiness.*

## EDUCATION { data-toc-label="Education" }

***Wagner College**, Staten Island, NY — Bachelor of Science in Computer Science, Minor in Mathematics*

