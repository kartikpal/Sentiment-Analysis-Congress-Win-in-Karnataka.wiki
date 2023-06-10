Welcome to the Sentiment-Analysis-Congress-Win-in-Karnataka wiki!

STEPS 

*  Imported necessary libraries for web scraping using Selenium.
*  Defined the path to the ChromeDriver executable and initialized the Selenium web driver.
*  Set the URL of the YouTube video for which you want to scrape the comments.
*  Navigated to the YouTube video page using the web driver.
*  Scrolled down the page multiple times to load more comments.
*  Extracted the comments using CSS selectors and stored them in a list.
*  Saved the comments to a CSV file named "comments.csv".
*  Imported additional libraries for text preprocessing, sentiment analysis, and visualization (NLTK, pandas, wordcloud, matplotlib).
*  Downloaded necessary NLTK resources (only required for the first run).
*  Loaded the comments from the CSV file into a pandas DataFrame.
*  Preprocessed the comments by tokenizing, removing stopwords, and converting them to lowercase.
*  Performed sentiment analysis on each comment using the VADER (Valence Aware Dictionary and Sentiment Reasoner) sentiment analysis tool.
*  Added the sentiment scores to the comments DataFrame.
*  Saved the updated DataFrame to a new CSV file named "comments_with_sentiment.csv".
*  Counted the number of positive, negative, and neutral sentiments based on the compound sentiment scores.
*  Calculated the overall sentiment based on the counts of positive, negative, and neutral sentiments.
*  Printed the overall sentiment.
*  Generated a word cloud from the comments using the WordCloud library.
*  Plotted and displayed the word cloud using matplotlib.