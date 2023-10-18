# Understanding the Activity Diagram for Developers
## Introduction:
The activity diagram in the Tahbeer software documentation provides a visual representation of the workflow and interactions within the system. This page aims to help developers understand the activity diagram and its significance in the software development process.

## Detailed Explanation:
The activity diagram outlines the sequence of activities in the Tahbeer software. Here's a step-by-step explanation of the activities depicted in the diagram:

<img src="https://github.com/GhalaMansour/group/blob/main/%D9%84%D9%82%D8%B7%D8%A9%20%D8%B4%D8%A7%D8%B4%D8%A9%202023-10-18%20041051.png" width="33%" />

1.  "Check input":

* In this step, you are verifying whether there is any input to process.
2. "If there is input":

* If there is input available, you move forward to perform a specific action, which is "Extract the noise from the voice."
3. "If the input is empty":

* If the input is determined to be empty, you take an alternative action by displaying an error message that says "Re-read." This instructs the user or system to reread or provide input again.
 
 In summary, this flowchart represents a sequence of steps for checking input. If there is input, it proceeds to extract noise from the voice. If the input is empty, it prompts the user to re-read or re-enter the input data.


<img src="https://github.com/GhalaMansour/group/blob/main/%D9%84%D9%82%D8%B7%D8%A9%20%D8%B4%D8%A7%D8%B4%D8%A9%202023-10-18%20041235.png" width="30%" />
<img src="https://github.com/GhalaMansour/group/blob/main/%D9%84%D9%82%D8%B7%D8%A9%20%D8%B4%D8%A7%D8%B4%D8%A9%202023-10-18%20041225.png" width="33%" />

1. User enters the application.
1. The welcome page is displayed, containing the application logo and a verse emphasizing the importance of reading the Qur'an correctly.
1. The user selects the type of Qiraat and the type of learning (recitation or memorization).
1. An interface is displayed, showing the index of the Surahs of the Holy Qur'an with their respective verse counts.
1. The user selects a specific Surah they want to recite or memorize.
1. An interface appears, displaying all the verses of the chosen Surah.
1. The user selects a specific verse to start from.
1. Depending on the user's choice (recitation or memorization), the system displays the Surah name and either shows or hides the verse text.
1. The user starts reciting or memorizing the verse.
1. The system detects and highlights any mistakes made by the user, such as errors in Harakat or Tajweed.
1. If a mistake is detected, the system explains the mistake and its type.
1. The user can review the explanation by selecting the corresponding verse number.

## Conclusion:
Understanding the activity diagram is crucial for developers working on the Tahbeer software. It provides a visual representation of the workflow and helps ensure the accurate implementation of recitation and memorization functionalities. By following the explanations, code examples, and best practices mentioned on this page, developers can effectively contribute to the development of the Tahbeer software.

[back](https://github.com/GhalaMansour/group/wiki#tahbber--)