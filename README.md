Download Link: https://assignmentchef.com/product/SOLVED-Statistics

<p></p>
<p>
	Please answer the questions below in the R markdown file (.Rmd) provided.&nbsp; You must download the R markdown file and enter your answers to the questions under the relevant question sections.&nbsp; Remember to create a new project folder with the correct folder structure!&nbsp; Download the data required for this assignment and put it in your 'data' folder.&nbsp; When you are happy with your answers, upload the R markdown file you created (the one that contains your answers to the questions) and any figures that were saved as part of the assignment.&nbsp; Don't forget to hit the 'submit' button once you have uploaded everything.&nbsp; You are allowed unlimited submission attempts before the deadline, so don't worry if you forgot to upload something or forgot to answer a question, you can make changes and upload a new submission any time before the deadline.&nbsp; Make sure to save your work on your own PC (or to your OneDrive account) so that you don't lose your work.
</p>
<p>
	Before answering the questions, test out the R markdown file to see if it will 'knit' to html output from the outset.&nbsp; Once you have that working, you can make your additions/changes in order to answer the questions below.&nbsp; It is good practice to test the html 'knit' each time you make a change to your R markdown file to make sure that your code is correct and you haven't made any errors or typos etc.&nbsp; There may be some questions you cannot answer.&nbsp; If this happens and a it means you can't test whether your R markdown file will 'knit' correctly for a subsequent question, use the comment function to comment out the R code that isn't working.&nbsp; If a subsequent answer depends on having created a column from a previous question to which you did not know the answer (i.e., you couldn't work out how to create the new column), use an existing column from the tibble to answer the subsequent question.&nbsp; Your answer will not receive a full score, but if you get the syntax correct and just insert the wrong column you will get most of the points for that question.
</p>
<p>
	Please do your best to structure your code well with useful commenting and indentation, section headers, etc.
</p>
<p>
	Question 1:
</p>
<p>
	Adjust the 'author' and 'date'&nbsp; of your R markdown file to reflect your own name and the date on which you started to work on the assignment. [2 points]
</p>
<p>
	Does your .Rmd file 'knit' to html after you downloaded it?&nbsp; If not, make the necessary changes/additions in order to make it work? (Hint: take a look at the portion of the markdown file where packages are being loaded and think about how that relates to the error message you receive). [2 points]
</p>
<p>
	Question 2:
</p>
<p>
	After loading the data as a tibble, carry out a random inspection of the contents of the tibble (the data).&nbsp; Insert code under the section corresponding to Question 2 to do this 4 times, each time using a different function. [4 points]
</p>
<p>
	While inspecting the data, did you notice anything about the data that you think is important to keep in mind during your data analysis?&nbsp; If so, does this apply to all columns, or only some columns in the tibble?&nbsp; Please explain your reasoning. [2 points]
</p>
<p>
	Please describe any differences you observe between the output in the html file produced by each of the 4 functions.&nbsp; Write your answers in the allocated space in the R markdown file. [5 points]
</p>
<p>
	Question 3:
</p>
<p>
	The data you downloaded are taken from the Subtlex-UK database.&nbsp; Subtlex is a project designed to collect large corpora of statistics related to lexical items, e.g.,&nbsp; ratings, scores, counts/frequencies, etc.&nbsp; These are derived from millions (or these days billions) of instances of the lexical items in the database, originally taken from book or newspaper subtitles.&nbsp; There are separate corpora for different languages, and even different dialects of the same language (hence the 'UK' part refers to data on UK English).&nbsp; This corpus is actually based on data taken from BBC British television programs, which are considered to be more representative of the current language use in the UK.&nbsp; You can read more about these data if you are interested in the following paper.&nbsp; We are not going to work with all the data from this database, so let's make a sensible sub-selection using the 'dplyr' functions we learned about in class.
</p>
<p>
	Important: In order to get a full score your answer should use the '%&gt;%' to create a pipeline for the different data wrangling steps in a-e below.
</p>
<p>
	First, select the columns with the following names (make sure the new/updated tibble has the columns in the order in which they are mentioned here): 'Spelling', 'DomPoS', 'BNC_freq', 'Zipf'. [2 points]
</p>
<p>
	Next, filter the data based on the 'DomPoS' column to include only adjectives and nouns in the tibble. [2 points]
</p>
<p>
	Create a new column in the tibble called 'FreqLog10' that takes the base 10 logarithm of the frequency of each lexical item (Hint: the frequency is in the 'BNC_freq' column). [2 points]
</p>
<p>
	Rename the columns to have more intuitive and convenient column labels.&nbsp; Call the first column 'Word'; the second column 'PoS' (this indicates Part of Speech); the third column 'Freq' (this indicates word frequency). [2 points]&nbsp;
</p>
<p>
	Sort the tibble in reverse alphabetical order according to the 'Word' column. [2 points]&nbsp;
</p>
<p>
	Do you notice anything strange about the 'FreqLog10' column?&nbsp; Try to work out why by comparing it to the 'Freq' column and share your conclusion. [2 points]
</p>
<p>
	Question 4:
</p>
<p>
	Now create some figures using ggplot2 to explore the data and at each step display the figure you created in your html output file.&nbsp; You must use ggplot2 to get a full score.
</p>
<p>
	Create a figure called 'fig1' that uses geom_text() to display the word frequency ('Freq' column in our tibble) on the x axis and the corresponding log transformed lemma frequency ('Zipf' column in our tibble) on the y axis.&nbsp; For the text labels use the 'PoS' column and set the theme for the plot to theme_minimal(). [5 points]
</p>
<p>
	Create a new figure called 'fig2' that uses geom_boxplot() to display the frequency ('Freq' column in our tibble) on the y axis as a function of part of speech ('PoS' column in our tibble) on the x axis.&nbsp; Before plotting first exclude frequency values higher than 1000.&nbsp; Set the theme for the figure to theme_light(). [6 points]
</p>
<p>
	Use the grid.arrange() function to combine 'fig1' and 'fig2' into a single figure (fig1 above fig2) and call it 'fig3'.&nbsp; Display 'fig3' in your html output as well. (Hint: don't forget to load the 'gridExtra' library). [3 points]
</p>
<p>
	Use the ggsave() function to save 'fig3' into the 'figures' folder in your project folder with the filename 'fig3.png'. (Hint: Use ?ggsave() to inspect the R help documentation for this function to see how to specify the argument for selecting the correct figure). [2 points]
</p>
<p>
	Question 5:
</p>
<p>
	Go through your R markdown document and change the section headings "Question 2", "Question 3", and "Question 4" from minor titles to major titles in the html output. [1 point]
</p>
<p>
	Go to line12 in your R markdown file and make the text there display as bold text after you 'knit' the file to html. [1 point]
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com