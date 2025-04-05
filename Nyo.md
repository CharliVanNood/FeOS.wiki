## Who is Nyo
Nyo, otherwise known as NyoBot is ported over from a small discord bot I once made.  
Nyo is here to assist you in some small tasks or help you with questions.  
Some functions are still missing, real Nyo was able to search Wikipedia and that way answer more complex questions.  

## Reason of adding
I wanted to port over a quick fun little project and Nyo looked like a fun thing to remake.

## Compromises
While I made this my string drivers weren't as good yet, so all words are converted to tokens.  
This means the words `hello`, `lehlo`, `olleh` are all seen as the same, as long as the amount of letters is the same.  
To slightly combat this issue letters later on are weighed as more.  
This means the token for h is times 1, e times 2, and so on.  
This is not a perfect system so if you want to improve it, please do :D