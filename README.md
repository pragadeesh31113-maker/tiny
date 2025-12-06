PS-01: Intelligent Evaluation of Handwritten Answer Sheets 

🎯 The Challenge 
Manual evaluation of handwritten academic answer sheets is slow, error-prone, and inconsistent. Teachers struggle with poor handwriting and unstructured formats. The goal is to build a Multi-Agent AI System that automates the ingestion, reading, and grading of handwritten scripts. 

🧩 Key Deliverables 

Document Ingestion: An agent that accepts scanned PDFs/Images, performing OCR and format validation. 

Student Info Extraction: Automatically parse Name and Student ID from specific zones. 

Answer Segmentation: Split the page into specific answers mapped to question numbers. 

Grading Agent: Compare the extracted text against a "Key Answer" using semantic similarity or LLM evaluation. 

Output: Structured JSON with scores per question and a final total. 

🛠️ Suggested Tech Stack: TrOCR, Google Cloud Vision, LangChain/CrewAI, FastAPI, React. 

 

PS-02: Automated Analysis of Hand-Drawn Diagrams 

🎯 The Challenge 
Grading diagrams (e.g., biology sketches, flowcharts, circuit diagrams) is highly subjective. Create an AI pipeline that evaluates scanned hand-drawn diagrams based on neatness, labeling accuracy, and conceptual correctness. 

🧩 Key Deliverables 

Image Recognition: Identify shapes, arrows, and distinct regions in a sketch. 

Label Verification: Use OCR to read handwritten labels and check if they point to the correct parts of the diagram. 

Relevance Check: Compare the drawn diagram against the question asked (e.g., "Draw a mitochondria"). 

Scoring & Feedback: Generate a score with a justification (e.g., "Labels are correct, but the structure is missing key components"). 

🛠️ Suggested Tech Stack: OpenCV, CLIP, LayoutLM, Azure Custom Vision. 

 

PS-03: Personalized Learning & Class Analytics Dashboard 

🎯 The Challenge 
Raw scores are not enough. Schools need deep insights into student performance. Build an analytics engine that takes auto-scored data and generates personalized feedback reports and classroom-level insights. 

🧩 Key Deliverables 

Student Feedback Agent: Generate a narrative report for the student (e.g., "You are strong in Physics concepts but struggled with calculations in Q4"). 

Classroom Analytics: Visualize score distributions, identifying "Hard Questions" (where most failed) vs. "Easy Questions." 

Peer Grouping: Algorithmically suggest study groups by pairing students with complementary strengths (e.g., Student A is good at Theory, Student B is good at Logic). 

🛠️ Suggested Tech Stack: Pandas/NumPy, Streamlit/React for Dashboards, OpenAI API for narrative generation. 

 

PS-04: Text-to-Architecture: The AI System Architect 

🎯 The Challenge 
Bridge the gap between business requirements and technical design. Build an application that transforms a natural language description (e.g., "I need a scalable e-commerce app with a Redis cache and Stripe integration") into an editable system architecture diagram. 

🧩 Key Deliverables 

Intent Parsing: Extract components (DB, Server, Cache) and relationships from text. 

Diagram Generation: Auto-generate Python code (using the diagrams library) to render the visual architecture. 

Chat-Based Iteration: Allow users to modify the diagram via chat (e.g., "Replace the SQL DB with MongoDB"). 

Validation: An "Architect Agent" that flags issues (e.g., "Security Warning: Your database is exposed to the public internet"). 

🛠️ Suggested Tech Stack: Python diagrams library, Graphviz, LangGraph, GPT-4/Claude. 

 

PS-05: "DataScout" – Autonomous Database Explorer 

🎯 The Challenge 
New employees often struggle to understand massive legacy databases. Build an autonomous agent that crawls a database connection, learns the schema, and answers questions about the data structure without human help. 

🧩 Key Deliverables 

Schema Crawling: Connect to a DB (SQL/Postgres) and catalog all tables and columns. 

Pattern Recognition: Sample data to guess the context (e.g., "Table 'T_99' contains email addresses, so it is likely a User table"). 

Q&A Interface: Allow users to ask, "Where is customer transaction data stored?" and get the correct table/column name. 

🛠️ Suggested Tech Stack: SQLAlchemy, Pandas, LangChain SQL Agent. 

 

PS-06: "DataRef" – Data Quality & Comparison Agent 

🎯 The Challenge 
Organizations often have duplicate tables (e.g., users_v1 and users_new). Build an agent that compares two similar tables and determines which one has higher data quality. 

🧩 Key Deliverables 

Automated Comparison: Compare schema and row counts of two tables. 

Quality Scoring: Calculate a "Quality Score" (0-100) based on null values, duplicates, and data consistency. 

Recommendation: Output a report: "Use users_new because it has 98% completeness compared to users_v1 (80%)." 

🛠️ Suggested Tech Stack: Great Expectations, Pandas, Streamlit. 

 

PS-07: Telecom Bill Summarizer & Plan Recommender 

🎯 The Challenge 
Customers are often on the wrong mobile plans, wasting money or paying overage charges. Build an app that parses a PDF telecom bill, analyzes usage behavior, and recommends the best-fit plan from a catalog. 

🧩 Key Deliverables 

Bill Parsing: Extract data usage (GB), talk time (mins), and SMS count from PDF bills. 

User Profiling: Classify the user (e.g., "Heavy Data User," "Roamer," "Minimalist"). 

Plan Matchmaking: Compare current usage against a database of available plans to find the cheapest option that covers their needs. 

ROI Output: Show the user: "Switch to Plan B to save $15/month." 

🛠️ Suggested Tech Stack: Tesseract OCR, PyMuPDF, Rule-based matching engine. 

 

PS-08: Legacy BI Report Converter 

🎯 The Challenge 
Migrating reports from legacy tools (Tableau/SSRS) to modern platforms (Looker/PowerBI) is manual and tedious. Create an agent suite that reads legacy report definitions and attempts to convert them into a modern schema. 

🧩 Key Deliverables 

Source Parser: Read XML/JSON metadata from a legacy report file to understand charts, axes, and filters. 

Translation Layer: Map legacy logic (e.g., SUM(Sales)) to the target syntax (e.g., LookML). 

Visual Validator: Compare the intent of the original report with the generated output to ensure accuracy. 

🛠️ Suggested Tech Stack: XML Parsing, Regex, Generative AI for code translation. 

 

PS-09: The "Trustworthy" Document Analyst 

🔍 Context: 
In legal, medical, and corporate environments, professionals spend hours scanning hundreds of pages of contracts and policy manuals to find specific clauses. 
🛑 The Problem: 
Current "Ctrl+F" searches miss context (synonyms, implied meanings), and standard AI chatbots often "hallucinate"—inventing facts that don’t exist in the document. This makes AI unusable for high-stakes decision-making. 
🎯 The Challenge: 
Build an intelligent document query system that allows users to ask questions in natural language and receive answers backed by proof. The system must retrieve the correct information and, crucially, point to the exact page or clause source to verify the claim. 

 

PS-10: The Intelligent Meeting Steward 

🔍 Context: 
Modern work involves endless meetings. While transcripts exist, they are often messy, disorganized, and too long to read. 
🛑 The Problem: 
Valuable insights and commitments get lost in the noise of conversation. Teams often leave meetings without clarity on who is supposed to do what and by when, leading to dropped tasks and lack of accountability. 
🎯 The Challenge: 
Create an automated "Meeting Steward" that transforms raw, unstructured conversation logs (audio or text) into a structured business artifact. The challenge is to filter out the noise and accurately extract Executive Summaries, Key Decisions, and a concrete list of Action Items with assigned owners. 

 

PS-11: The Context-Aware Communication Assistant 

🔍 Context: 
Effective communication requires adapting one's tone to the audience—what works for a close colleague appears unprofessional to a client. 
🛑 The Problem: 
Non-native speakers, junior employees, or stressed professionals often struggle to convey the right "vibe" in their emails. A message meant to be direct can come across as rude, while a polite message may sound unconfident. 
🎯 The Challenge: 
Develop a real-time writing assistant that detects the sentiment of a draft message and allows the user to instantly "pivot" the tone. The system must be able to rewrite the same core message into distinct personas (e.g., Professional, Empathetic, Assertive) without losing the original meaning. 

 

PS-12: The unbiased Resume Gap Analyzer 

🔍 Context: 
The hiring process is opaque. Candidates apply blindly, and recruiters are overwhelmed by volume, often missing good candidates due to fatigue. 
🛑 The Problem: 
Job seekers rarely get feedback on why they weren't selected, and HR managers struggle to objectively compare a resume against a job description (JD) quickly. Subjective bias often creeps in. 
🎯 The Challenge: 
Build an objective analysis tool that ingests a Resume and a Job Description to perform a "Gap Analysis." The goal is not just to say "Match/No Match," but to provide a detailed breakdown of Missing Skills, Experience Gaps, and specific recommendations on how the candidate can bridge that gap. 

 

PS-13: The E-Commerce Content Genie 

🔍 Context: 
Online selling is competitive. The quality of a product listing (title, description, bullets) directly impacts its search ranking and sales conversion. 
🛑 The Problem: 
Small business owners often have great products but poor marketing skills. They list products with dry, technical specifications (e.g., "Size: M, Material: Cotton") which fails to engage customers or rank on search engines. 
🎯 The Challenge: 
Create a system that takes raw, boring product attributes and transforms them into high-converting marketing assets. The challenge is to generate SEO-optimized titles and "emotional" product storytelling that highlights benefits over features (e.g., turning "100% Cotton" into "Breathable fabric that keeps you cool all day"). 

 

PS-14: The "Smart Escalation" Support Bot 

🔍 Context: 
Small businesses run on WhatsApp/Messaging apps but cannot afford 24/7 human support agents. 
🛑 The Problem: 
Simple chatbots are frustrating—they get stuck easily. Human agents are expensive and sleep at night. There is a disconnect between automated convenience and human empathy. 
🎯 The Challenge: 
Design a hybrid support bot that handles routine queries (hours, pricing, status) autonomously but possesses the intelligence to recognize "Frustration" or "Complexity." The challenge is to build a seamless Escalation Protocol—detecting when to stop talking and hand over a summarized, structured context to a human agent so the customer doesn't have to repeat themselves. 

 

PS-15: The "Code Sensei" for Junior Devs 

🔍 Context: 
Junior developers and students often rely on copying code from forums without understanding the underlying logic. 
🛑 The Problem: 
Pasting code fixes the immediate error but creates a "knowledge debt." Developers miss opportunities to learn why the code works, leading to poor optimization and unmaintainable legacy code later. 
🎯 The Challenge: 
Build an educational coding companion that focuses on explanation over execution. The tool should accept complex code snippets and break them down line-by-line into plain English. Furthermore, it should identify inefficiencies (Bad Logic) and suggest optimizations, teaching the user why the new approach is better. 

 

PS-16: The "Vision-to-Voice" Accessibility Aid 

🔍 Context: 
Visually impaired individuals face daily barriers in navigating physical spaces filled with visual text (menus, street signs, document headers). 
🛑 The Problem: 
Existing tools often just dump raw text without context. A blind user needs to know not just what the text says, but the context of the scene (e.g., "Is this a safe place to cross?" or "Where is the vegetarian section on this menu?"). 
🎯 The Challenge: 
Develop a multi-modal accessibility assistant that acts as a digital pair of eyes. The system must process an image input, extract relevant text, understand the scene's context, and deliver the information via a clear, interactive Audio/Voice Interface. 

 

PS-17: The Intelligent Mood Tracker 

🔍 Context: 
Mental wellness requires self-awareness, but traditional journaling is often viewed as a tedious chore. 
🛑 The Problem: 
People experience mood swings and emotional patterns they don't recognize. Without data or reflection, it is difficult to identify triggers (e.g., "I always feel anxious on Sunday nights"). 
🎯 The Challenge: 
Create an interactive "Journaling Companion" that makes reflection engaging. The system should listen to the user's daily entries, automatically extract emotional data (tags, sentiment intensity), and visualize these hidden patterns over time, helping the user gain self-awareness without providing medical advice. 

 

PS-18: The Constraint-Based Lifestyle Coach 

🔍 Context: 
generic fitness and diet plans fail because they don't account for real-world limitations (time, injuries, dietary restrictions). 
🛑 The Problem: 
A "30-day shred" program is useless to a vegetarian with a knee injury and only 15 minutes of free time per day. Personalizing these plans manually is expensive and time-consuming. 
🎯 The Challenge: 
Build a hyper-personalization engine that accepts a user's specific constraints (Time, Equipment, Injuries, Diet) and generates a rigorous, feasible, day-by-day schedule. The output must be a logical plan that fits exactly into the user's stated life gaps, not a generic template. 

Use Arrow Up and Arrow Down to select a turn, Enter to jump to it, and Escape to return to the chat. 

 

 
