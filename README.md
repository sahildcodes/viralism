DIRECT YOUTUBE DATA COLLECTION:

To carry out the code necessary for our project, you have to generate a person YouTube Data API key. This can be done through the Google Cloud Console, the API key should be of type YouTube Data v3. Once you connect your API key to the code notebook, and install the necessary imports in the first cell, the code pulling data from YouTube should work. 

To match the structure of our code, you should save the API key to a separate file called my_api_info and name it as a variable youtube_api_key.

Steps 2 and 3 should then run smoothly to collect a sample of 500 videos and the corresponding video data from them.

Step 4 uses video IDs to collect previously posted videos from the same creators. This step is also where our virality multiplier for each video is generated. 

Step 5 imports the YouTube transcript API, and collects the transcript from every video in the sample it is available for. This code should run, however you might encounter IP blocking error; to collect the full set of data it will likely take a few days and implementing longer delays between requests. 


TRANSCRIPT ANALYSIS:

The next step is analyzing the transcripts using the LLM. In order to use the LLM, you need to generate a second API key from NaviGator. This is done by opening the NaviGator AI toolkit, going to virtual keys, and creating a new key. For model we used get-oss-120b.

To use the LLM, import OpenAI

The actual transcript analysis is defined in a single function that essentially provides all the rules to the LLM on how to analyze the transcripts and collect each variable

Since the previous code should have created a CSV containing all the data, this code should be able to access that CSV where the transcripts are contained. 

The code will analyze all transcripts that have not yet been analyzed, and print whether analysis for each video was successful or not. It should also save the data every 10 videos. Once all this data is collected, it should create and save to a new CSV.

LINEAR REGRESSION MODEL:


Video features data, virality baseline data, and transcripts are saved in virality_sample.csv

Transcript analysis data is saved in youtube_llm_analysis.csv
