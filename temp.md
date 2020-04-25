## A step-by-step of how the script executes (execution notes)                                                                                                                                  
1) Choose between two different types of permutation options/methods                                                 
2) Choose between printing the permutations to the screen or saving them to a file                                   
    2.1) If saved to a file                                                                                          
        2.1.1) The user will provide a name that will be used for the file                                           
        2.1.2) That file is then create                                                                              
3) User will enter a word or string of characters that will be used for the permutation                              
    3.1) If the word/string has duplicate letters/characters                                                         
        3.1.1) If permutation method/option 1 is being used                                                          
            3.1.1.1) The user will be given the option to 1) continue with duplicate outputs 2) remove duplicates 3) 
                     stop and exit the script                                                                        
        3.1.2) If permutation method/option 2 is being used                                                          
            3.1.2.1) The duplicate letters/characters will automatically be removed                                  
4) The user will enter the length of the output string (each permutations created)                                   
   (e.g. output_length = 6  =>  xxxxxx)                                                                              
5) Depending on the user's response to step/part 2                                                                   
    5.1) If saved to file                                                                                            
        5.1.1) The user will be informed about the approximate size of the file, then asks the users if they'd       
               like to continue                                                                                      
    5.2) If printed to the screen                                                                                    
        5.2.1) The user will be informed about the total number of permutation that will be printed to the screen,   
               then asks if they'd like to continue                                                                  
6) The script performs the permutations and either saves the permutations to a file or prints them to the screen     
                                                                                                                     
Examples/explanations of the two permutation types                                                                   
==================================================                                                                   
* Option 1: Permutation only uses the characters provided by the user; no more, no less (with partial/no repetition) 
  (uses factorials to find that total number of outputs (uses both equations: 'n!' and 'n!/(n-r)!'))                 
    - If the user provides 'nickle', the script will only use the characters in 'nickle'                             
* Option 2: Permutation will take the characters provided by the user, then multiply each character by the length    
  of the output string (with repetition) (uses exponents to find the total number of outputs (uses the equation:     
  n^(r)))                                                                                                            
    - If the user provides 'nickle', then chooses the output length of 6, the script will turn the string into       
      'nnnnnniiiiiicccccckkkkkklllllleeeeee', and the first output would look like 'nnnnnn'                          
+ Key for above equations                                                                                            
    n = number of characters in input                                                                                
    r = number of characters in output                                                                               
                                                                                                                     
Notes                                                                                                                
=====                                                                                                                
* In order to identify/prevent duplicates from being created/output to the screen/file, two things have been done:   
    - If the permutation type being used is option 1 and the input string used for the permutation has duplicate     
      letters, the user will be informed and given the option to                                                     
        1) continue with duplicate outputs                                                                           
        2) remove duplicates                                                                                         
        3) stop and exit script                                                                                      
    - If the permutation type being used is option 2 and the input string used for the permutation has duplicate     
      letters, the script will automatically remove those duplicate letters                                          
        + This is done due to the fact that each character will already be multiplied by the length of the output    
          (see 'Examples/explanations of the two permutation types' above for more info), therefore it is not        
          needed to have a letter that will then cause twice or thrice or etc. the amount of what is should be       
* If the permutations are being saved to a file and for some reason the script is stopped (due to manually stopping  
  it, etc.) and the file that was created is still empty/no permutations have been written to it, it will be deleted 
* There's one thing to keep in mind about the approximate size of 'file_name' that is displayed right before         
  the permutation begins                                                                                             
    - Windows uses base 2 (binary)/the JEDEC standard prefixes for file sizes while macOS and almost all, if not     
      all, Linux distributions use base 10 (decimal)/SI standard prefixes. This means that while Windows requires    
      1024KB to make 1MB, macOS and most Linux distributions require 1000KB to make 1MB. (This is a very dumbed      
      down version of how this works, so if you really want to understand it, you should do your own research).      
      Due to this, I needed to give different byte conversion size(s), depending on what operating system the        
      script is being executed on. You can see where and how I did this exactly on the two lines with A.1. by them.  
      (Around lines 320-340)                                                                                         
* When using permutation option 1, the max string output (permutation length) must be less than or equal to the      
  length of the input string. But if when using permutation option 2, there is no max string output.                 
    - Permutation option 1: If the total number of characters used for the input string was 10, the total number of  
      characters that can be in the output string (permutations) can be anywhere from 1-10.                          
    - Permutation option 2: If the total number of characters used for the input string was 10, the total number of  
      characters that can be in the output string (permutations) can be anywhere from 1-infinity 