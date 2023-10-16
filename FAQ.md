* What is the purpose of the Tahbeer software?
   - The Tahbeer software is designed to assist users in reciting and learning the Holy Qur'an accurately and efficiently through the use of machine learning and natural language processing techniques.

* How accurate is the Tahbeer software in detecting recitation errors?
   - The Tahbeer software has achieved high accuracy, with the Random Forest algorithm reaching 100% accuracy in detecting recitation errors during testing.

*  Does the Tahbeer software provide explanations for recitation mistakes?
   - Yes, the Tahbeer software provides explanations for recitation mistakes. It highlights errors in different colors, such as red for Harakat mistakes and yellow for Tajweed mistakes, and allows users to access detailed explanations for each mistake.
 
## What ML model/algorithms/techniques do you use?

Our speech-to-text model is primarily based on converting Arabic text using the Google API to recognize the text's character. It has been modified and improved to meet our specific use case.

The dataset was collected utilizing Google Forms and Qur’anic audio websites and then labeled manually. A set of machine learning algorithms has been tried and tested. 

There were two types of mistakes covered in this project:
1. the Harakat, and Tajweed rules were covered by machine learning (ML). 
2. Second type, forgetting a word, replacing (word, word), forgetting (verse), and replacing (verse, verse) were covered using natural language processing (NLP).


## How to switch between reciters in listening mode?
Tahbeer app has 5 different reciters to choose from. If you wish to change the reciter in listening mode, please follow the steps below: 

* From the Quran Reader, long tap any Ayah 
* Tap on "Listen" 
* Under the Playback settings, and at the reciter, tap on the arrow down button to the right side of the reciter's name 
* Choose the reciter you want and tap on "Start" 


## How to switch between Recitation and Listening Modes?

1- Through the Application settings;
* From the main Dashboard, tap on the settings gear icon on the top right of the screen
* scroll down to "Interaction Mode" 
* Simply toggle between "Recite"  and "Listen" according to your needs! 

2- Through the Quran reader: 
* From the main Quran Page, hold the green circular microphone button at the bottom right of the screen {Or the green circular Play button if you're in the listening mode}
* A pop-up will show with the "Listen" or "Recite" options 
* Select the mode you want and you're now switched to it accordingly! 
## [Back](https://github.com/GhalaMansour/group/wiki/Software-Docoumntion)
