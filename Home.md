# Contains week 04 answers for the exercises 
# Task 01 

Timing attack 

1.	Brief explanation of what side-channel the attack uses and how:
Timing attacks exploit variations in execution time of cryptographic operations. In other words, the security breach which lets the attacker find the weakness in the security system of the computer or the network by studying carefully about how long will it take to give an output for different inputs. By measuring the time, it takes to perform certain operations, attackers infer information about secret keys or data.

2.	What systems does it affect?
Timing attacks can affect many systems, particularly those which are using cryptography for security. This includes web servers, databases, and secure communication protocols.

3.	What information is leaked via the side channel?
•	cryptographic keys
•	plain-text data
•	access credentials by observing variations in execution time during cryptographic operations.

4.	Is there a documented case of it being used in a real-life attack?
One of most remarkable examples for timing attack is the Lucky Thirteen attack which happened in February 2013. It targeted the Transport Layer Security (TLS) protocol, revealing the length of the MAC-then-encrypt-then-MAC construction. This leakage allowed the attackers to recover plaintext data.

5.	Has it been fixed? If yes, how it was fixed?
Yes, it has been addressed through protocol modifications and software patches. Lucky Thirteen, for instance, prompted changes in the TLS protocol to mitigate timing-based attacks. Implementations were advised to use constant-time cryptographic operations, among other measures.
Sources:
1.	Lucky Thirteen Attack: https://en.wikipedia.org/wiki/Lucky_Thirteen_attack 
2.	Timing Attacks: https://crypto.stanford.edu/~dabo/pubs/papers/TimingAttacks.pdf

# Task 02 

Slowloris Denial-of-Service (DoS) Attack:
1.	How it works:
As mentioned in the question the Slow Loris is a stealthy Denial-of-Service (DoS) attack that operates by establishing numerous simultaneous connections to a target web server. It sends HTTP requests at an exceedingly slow pace, often just one byte at a time. This keeps the server's connections alive, preventing it from serving legitimate requests.

2.	Why is it unique while compared to the other high bandwith DDoS attacks?
Slowloris stands out because it doesn't rely on massive traffic volumes like other high-bandwidth DDoS attacks. Instead, it exploits the server's vulnerability in handling concurrent connections, making it challenging to detect and effective with fewer attacking resources. 
These slowloris cannot be detect by any firewalls since these are real valid http requests but is sent in a super slow manner. Hence keeps the server alive keeping the real requests from real users in que.

3.	What are the effects of the attack?
The Slow Loris attack can severely slow down or completely incapacitate a web server. By maintaining connections for extended periods. Hence it makes the server exhausted resulting of denying request from real users. If slowloris attack is done with many computers, it is possible even to bring small sites into a “shutdown”



4.	How can you mitigate/prevent the effects of the attack?
To defend against Slowloris attacks, the following mitigations can be used:
•	Set limits on the maximum connections per IP address.
•	Employ intrusion detection systems to identify and block slow or incomplete requests.
•	Use load balancers with rate limiting to distribute incoming traffic evenly and protect against slow attacks.

5.	Are there any notable instances of this style of attack being performed?
The following could be found directly from the web as examples for slowloris attacks.
•	In 2009, Iran accused the US of launching Slowloris attacks against its government websites. The attack lasted for several weeks and caused significant disruption to the targeted sites. 
•	In 2011, the website of the CIA was reportedly targeted by a Slowloris attack by the hacker group LulzSec. The attack caused the website to be unavailable for several hours. 
•	In 2018, a Slowloris attack was launched against several banks in Russia, causing their websites to become inaccessible. The attack was reportedly carried out by a group of hackers known as MoneyTaker. 

Sources:
•	https://owasp.org/www-community/attacks/Denial_of_Service
•	Understanding and Mitigating Slowloris DoS Attacks
•	https://www.youtube.com/watch?v=qZ60NBPSoho  
•	https://www.youtube.com/watch?v=XiFkyR35v2Y 
•	Examples - https://www.indusface.com/blog/what-is-slowloris/ 

# Task 03

## Subtask 01
![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/7ca26cad-d29f-477c-b65d-a5f4236ff366)


![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/f40b51d4-3b26-47f0-8aef-0dcff1df73ae)


![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/3e288b8e-4b38-4c68-88d3-96102b6c44f7)



## Subtask 02

 
![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/a5035062-1c6b-42c2-80e2-53fa2b1dc2ff)



The cookies are Generated according to the Epoch Time. This is clearly seen by the 7th line of the code. So Epoch time is a fixed reference used in computer programming which is used to measure the date and time. The reference point starts from 1st January 1970 at 000000H. 


## Subtask 03

![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/3e85407a-4d80-4ef7-906e-923f6237bba6)


![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/73e5085b-d0e6-4a94-96ec-ba8a30952f4c)


![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/8f3c79f3-219d-48f1-ba17-e2eea6f75409)


![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/29e5711c-b613-46f6-8f1b-dfeab302c70e)


![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/4d3083ab-2349-40cf-aff3-12a45b66e055)


![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/a14f9357-324a-45a2-88d1-a329a1ca377a)


![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/98acc7af-293e-4784-9545-f19041bb0c82)


![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/55d534e0-3094-4d88-9cdf-0b6d6a7e0df3)

![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/1b4df7b5-d2b2-4509-bbde-67d10d08ea07)


In the brute force attempt, it tries all the 24 attempts. But only one is clearly seen successful which is shown in the above picture which indicates “welcome to password protected area admin”. If an attempt is failed it is clearly gives out a message in the website which reads from the backend, which says “Username and/or password incorrect.” 

## Subtask 04

![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/d5942e9f-5c38-4669-b72e-ea46743eeef4)

![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/df4ed562-4d11-4680-88be-cb3397e6d31b)


## Subtask 05


![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/ced0c34a-c89f-4d74-a834-d7325fdd45d4)

![image](https://github.com/PS-RANASINGHE/Week-04-exercise/assets/88810055/2a9bfdf1-7983-4904-a8ef-f5296ba6078e)


Running the Hydra code took approximately 10 minutes to crack the 4 lettered password babc. Coded started running at 1833H local computer time and finished running the code at 1843H local computer time. The code used to crack the password is as follows.

`docker run --network="host" vanhauser/hydra -V -f -I -l admin -x 1:4:a "http-get-form://localhost/vulnerabilities/brute/:username=^USER^&password=^PASS^&Login=Login:H=Cookie:PHPSESSID=o7i6viu266kpnlt40srcd3cbl3; security=low:F=Username and/or password incorrect."`


 Week-04-exercise wiki!
