DIRECT YOUTUBE DATA COLLECTION:

To carry out the code necessary for our project, you have to generate a person YouTube Data API key. This can be done through the Google Cloud Console, the API key should be of type YouTube Data v3. Once you connect your API key to the code notebook, and install the necessary imports in the first cell, the code pulling data from YouTube should work. 

To match the structure of our code, you should save the API key to a separate file called my_api_info and name it as a variable youtube_api_key.

Steps 2 and 3 should then run smoothly to collect a sample of 500 videos and the corresponding video data from them.

Step 4 uses video IDs to collect previously posted videos from the same creators. This step is also where our virality multiplier for each video is generated. 

Step 5 imports the YouTube transcript API, and collects the transcript from every video in the sample it is available for. This code should run, however you might encounter IP blocking error; to collect the full set of data it will likely take a few days and implementing longer delays between requests. 


TRANSCRIPT ANALYSIS:

The next step is analyzing the transcripts using the LLM. In order to use the LLM, you need to generate a second API key from NaviGator. This is done by opening the NaviGator AI toolkit, going to virtual keys, and creating a new key. For model we used get-oss-120b. We then place this key as a variable in a separate txt file, and import it to be used in the Notebook so that it isn't seen.

To use the LLM, import OpenAI

The actual transcript analysis is defined in a single function that essentially provides all the rules to the LLM on how to analyze the transcripts and collect each variable

Since the previous code should have created a CSV containing all the data, this code should be able to access that CSV where the transcripts are contained. 

The code will analyze all transcripts that have not yet been analyzed, and print whether analysis for each video was successful or not. It should also save the data every 10 videos. Once all this data is collected, it should create and save to a new CSV.

The code is broken up in two cells so that you can run the first part, connecting to the LLM, importing the necessary packages, and initializing the function, without starting to actually analyze the data. This way you can see how many transcripts have previously been analyzed and how many are remaining. Then you can run the code in the next cell, starting to analyze remaining transcripts.

We have a the head of a DataFrame showing what our data looks like for reference below. It is important to note that the LLM came up with slightly different count values for some of the videos when ran a second time to test the code. This makes sense since it is a machine and will not interpret the transcripts perfectly and the same each time, but this explains discrepancies between our submitted CSV and the DataFrame in this notebook. 

LINEAR REGRESSION MODEL:


These are the two CSV files created by our code:

Video features data, virality baseline data, and transcripts are saved in virality_sample.csv

Transcript analysis data is saved in youtube_llm_analysis.csv

To analyze the transcripts, which are contained in the virality_sample.csv, you will need to ensure that python can access the file and specify where it is located. For example, df = pd.read_csv("/Users/emilyblumhof/Desktop/virality_sample.csv"), my file was on my desktop, so the code specifies this. 
