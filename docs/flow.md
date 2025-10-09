The following describes the flow of the deep research platform that is completed in the backend with a cli interface 

After a given prompt,

 the system will generate a plan. The plan will be shown to the user and inlcude the queries it will make in the next step. The user will then either approve or update the plan, which will refine/ update the querires. These queries will then be passed to the research agent  who will use tavily to search for relevant sources.  Once the raw_sources.json file is created, the system to prompt the user to 

This md files of each sources will be ingested into the vector db. The next step is to retrieve the most relevant information for all sources (30-50 sources in total) , this is done using a combination of bm25 and vector similarity score, and will output a results.json file. 

This json file is sent to the llm strategy agent who will then make their own findings.md files. These files will be sent to the reporting agent who will compose a final report.md file. 

All intermediate files is stored locally in the artifacts directory a shown, the ui should be able to allow user to see any json and md files created in the intermediate steps. 

The final report will includen citations to the claims, that link directly to the document or results.json (not  decided yet)