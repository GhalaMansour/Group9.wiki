## What is the purpose of the Tahbeer software?
 The Tahbeer software is designed to assist users in reciting and learning the Holy Qur'an accurately and efficiently through the use of machine learning and natural language processing techniques. For more information click here [About Tahbeer](https://github.com/GhalaMansour/group/wiki/About-Tahbeer#what-is-the-tahbeer-project) 

## How accurate is the Tahbeer software in detecting recitation errors?
The Tahbeer software has achieved high accuracy, with the Random Forest algorithm reaching 100% accuracy in detecting recitation errors during testing.

## How does the program work?
By clicking on this [program workflow](https://github.com/GhalaMansour/group/wiki/Explain-how-the-program-works), you can access the page that provides a comprehensive overview of how the Tahbeer program operates, including the step-by-step description of its processes, such as input verification, voice analysis, text conversion, classification, error handling, and more.

## Does the Tahbeer software provide explanations for recitation mistakes?
Yes, the Tahbeer software provides explanations for recitation mistakes. It highlights errors in different colors, such as red for Harakat mistakes and yellow for Tajweed mistakes. It allows users to access detailed explanations for each mistake by pressing the verse number.
 
## What ML model/algorithms/techniques do you use?

Our speech-to-text model is primarily based on converting Arabic text using the Google API to recognize the text's character. It has been modified and improved to meet our specific use case.

The dataset was collected utilizing Google Forms and Qur’anic audio websites and then labeled manually. A set of machine learning algorithms has been tried and tested. 

There were two types of mistakes covered in this project:
1. the Harakat and Tajweed rules were covered by machine learning (ML). 
2. The second type, forgetting a word, replacing (word, word), forgetting (verse), and replacing (verse, verse) was covered using natural language processing (NLP).
***

 **Page 9**
## [Back](https://github.com/GhalaMansour/group/wiki#tahbber--)
