## High Level Approach
1. Create the socket
2. Connect it to the host on the right port
3. Parse command line args - I used argparse library
4. To get the word_list I copied the list into a txt file using curl and then used with open to read the file
5. Send the hello message to server and wait for the start response
6. Loop through and send valid guesses until we beat the wordle and get a 'bye' response. Then store the flags

## Challenges I Faced
1. One challenge I faced early on was reading the command line args, but with a google search, I found some docs for the argparse library which makes it easy for me to read them. 
2. When the arg '-s' is passed, I had to think about how the logic would flow and I had to search up how to send a tls encrypted message. 
3. Filtering was probably the hardest part because I ran into issues where my filter was too strict and I'd get errors saying there are no more words in the word list. I solved this by coming up with different cases for 0, 1, and 2 for the marks

## Guessing Strategy
My guessing strategy is quite simple now. i start off by sending a random word in the word list as my first guess. Then I send the 'guesses' history into my filter function in the loop. This filter loops through each word in the word list and then loops through each word in the guessed_word list. For each of these words, I loop through the characters and see what the mark was for that specific index. I check how many instances of the letter appears in the word to ensure that the case where there are multiple instances of the same character isn't missed. If the mark is 1 or a 2, and the character in the guessed_word doesnt exist in the word we're currently on or the character at guessed_word[i] isn't at word[i], respectively, then I know that the current_word is no longer a valid candidate and I ignore it. If it is still a valid candidate, I add it to the new_list and at the end of the function, we return this new_list and set the word_list to be this new_list, essentially filtering out all the words in the word_list that no longer matches the marks.

## Testing Code
I used the commands './client -s proj1.4700.network "banda.ab"' and './client proj1.4700.network "banda.ab"' essentially testing both the tls encrypted and non encrypted parts. Also, when I ran into issues with my filter(), I used the debugger to step into the function and see what was foing wrong.

## Disclosing
I had no help from Professor or the TA's. I used Google to search up how to create tls encrypted sockets, what was the best arg parsing libraries in python, and how the recv() and send() fucntions work in python. When searching these up, the AI overview of Gemini did pop up and I used the overview to see code on how to use the argparse library. Other than that, there was no use of generative AI.