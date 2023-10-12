# What is the Tahbeer Project?

***
The Tahbeer Project aims to enhance the accuracy of Qur'an recitation and improve the learning experience for Muslims. It uses advanced technologies like machine learning and natural language processing to provide a reliable tool that helps users read the Holy Qur'an correctly. The project's ultimate goal is to make Qur'an recitation easy and error-free, helping users improve their recitation skills effectively.

# Detaild OverView 
***
There were two types of mistakes covered in this project. First type, the Harakat, and Tajweed 
rules were covered by machine learning (ML). Second type, forgetting a word, replacing (word, word), 
forgetting (verse), and replacing (verse, verse) were covered using natural language processing (NLP). 
 The application allows the user to choose the type of learning whether recitation or memorization 
then choose the type of Qiraa from the seven Qiraat then choose the Surah. In this prototype, the recitation 
and Qirat HAFS BIN ASIM and Surat Al-Ikhlas available, the rest will be in the future work. Also, the 
application allows the user to choose to start reading the Quran, and the application tracks with it to see 
whether they read it correctly or not. To detect mistakes, the user's reading will go through several stages. 
(1) The features will be extracted from the user's voice and then sent to the ML component and send the 
sound as it is to the natural language processors component. (2) The user's voice features will be received 
and used machine learning models to classify the user’s reciting. (3) After the comparison process, it will 
show the user his/her mistakes in Harakat and Tajweed. (4) The natural roll processors receive the voice 
of the user and start a comparison between the user's voice and the correct verses (saved in the application) 
to know the replacement (word, verse), and missing (word, verse). Finally, it will show the user all the 
mistakes his/her commit with the red color’s for Harakat, and yellow for Tajweed. In conclusion, this 
project helps people to read the Qur'an correctly in an easy way. Next two sections show the project issues 
and future works.


# Example
***
<section id="overview">
  <title>Overview</title>
  <p>
    The Tahbeer Project focuses on improving the accuracy of Qur'an recitation and enhancing the learning experience for users, particularly in the areas of Harakat (diacritical marks) and Tajweed (recitation rules). To achieve this, the project utilizes machine learning (ML) for Harakat and Tajweed rules, and natural language processing (NLP) for detecting word/verse replacements, omissions, and additions.
  </p>
  <p>
    The project offers an application that allows users to choose between recitation and memorization, select from the seven Qiraat (recitation styles), and choose specific Surahs (chapters). The current prototype supports recitation and Qirat HAFS BIN ASIM, with Surat Al-Ikhlas available. Additional features and Surahs will be included in future work.
  </p>
  <p>
    The application tracks the user's Quran reading, providing real-time feedback on their accuracy. Mistakes in Harakat and Tajweed are detected through a multi-stage process. Firstly, the user's voice is analyzed, extracting relevant features sent to the ML component for classification. Secondly, the natural language processors compare the user's voice with correct verses stored in the application to identify word/verse replacements and omissions. Mistakes are displayed to the user, with Harakat highlighted in red and Tajweed highlighted in yellow.
  </p>
  <p>
    In summary, the Tahbeer Project offers an easy and accessible way for users to improve their Qur'an recitation skills. By leveraging ML and NLP technologies, the project provides real-time feedback on Harakat, Tajweed, and word/verse accuracy. The following sections will discuss project-related issues and future work.
  </p>
</section>

## [Back](https://github.com/GhalaMansour/group/wiki/Software-Docoumntion)
