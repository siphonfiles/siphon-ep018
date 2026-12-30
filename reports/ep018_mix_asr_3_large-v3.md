# ASR check (large-v3)

| line | result | differences (script → heard) | heard |
|---|---|---|---|
| a1 | OK 1.00 |  | To understand how this works, you have to forget what a cash machine looks like from the outside. |
| a2 | OK 1.00 |  | Inside, it's really three things, a safe full of notes, a mechanism that counts them out, and an ordinary computer. |
| a3 | OK 1.00 |  | Many of them run Windows, the same kind of system that might be on your desk. |
| a4 | CHECK 0.95 | asks → ask | When you put your card in, that computer ask your bank one question. Is this person allowed to have the money? |
| a5 | OK 1.00 |  | If the bank says yes, the computer tells the mechanism how many notes to count. |
| a5b | OK 1.00 |  | Engineers call that layer of orders XFS. It's a shared standard, so machines from different makers understand the same commands. |
| a6 | CHECK 0.95 | cash → cache | The safe is built to stop a crowbar. The weak point is the conversation between the computer and the cache. |
| a7 | OK 1.00 |  | Because the mechanism doesn't check who's asking, it just counts. |
| a8 | OK 1.00 |  | So if someone else is giving the orders, the bank never gets asked at all. |
| a8b | OK 1.00 |  | No card, no account, no transaction for anyone to dispute, just a machine doing what it was told. |
| b1 | OK 1.00 |  | The idea isn't new. In the summer of 2010, a security researcher named Barnaby Jack walked onto a stage in Las Vegas, |
| b2 | OK 1.00 |  | It was Black Hat, one of the biggest hacking conferences in the world. Beside him, two ordinary cash machines. |
| b2b | OK 1.00 |  | He had tried to give the same talk a year earlier. It was pulled at the last minute, after an ATM maker objected. |
| b3 | OK 1.00 |  | He didn't touch the safe. He didn't pick a lock. |
| b4 | OK 1.00 |  | One of the machines, he reached from somewhere else entirely, over a network. |
| b5 | OK 1.00 |  | The screen lit up with a single word, jackpot. A little tune started playing. |
| b6 | OK 1.00 |  | and the machines began to spit out money in front of the whole room. |
| b7 | OK 1.00 |  | He wasn't stealing, he was warning the industry. |
| b7b | OK 1.00 |  | The two makers whose machines he used had already fixed the flaws he showed, |
| b8 | OK 1.00 |  | His message was simple. These machines trust whatever is talking to them. |
| b9 | OK 1.00 |  | Barnaby Jack died in 2013. By then, the warning had already left the conference hall. |
| d1 | OK 1.00 |  | In February this year, the FBI put out an alert to banks across the country. |
| d2 | BAD 0.86 | thousand nine hundred → 900 | Since 2020, 1,900 jackpotting attacks had been reported in the United States. |
| d3 | BAD 0.84 | seven hundred → 700 | More than 700 of them happened in 2025 alone. |
| d4 | BAD 0.84 | twenty → 20; dollars → ∅ | that one year cost banks more than $20 million. |
| d4b | CHECK 0.92 | forty → 40; dollars → ∅ | Across the cases it has brought since 2021, the Justice Department puts the losses at roughly $40 million. |
| d5 | OK 1.00 |  | In the FBI's words, the cash can come out in minutes. And often, nobody notices until it's gone. |
| d6 | BAD 0.81 | two hundred and thirty thousand dollars → 230 000 | A week after Glendale, in Greenfield, another town near Milwaukee, about $230,000 came out of another bank's machine. |
| d6b | OK 1.00 |  | Nobody has said whether the two were connected. |
| d7 | BAD 0.71 | two hundred and thirty six thousand dollars → 236 000 | In Texas across one county more than $236,000 went the same way. |
| d8 | OK 1.00 |  | On New Year's Eve 2025, prosecutors say, a machine in Norwich, Connecticut was hit too. |
| d9 | OK 1.00 |  | And here's the part people get wrong. If you used one of those machines, your money was never in danger. |
| d10 | OK 1.00 |  | Jackpotting doesn't take money from accounts, it takes it from the machine. The bank, or the small business that owns the machine, pays. |
| d10b | OK 1.00 |  | Which is also why most people have never heard of it. |
| e1 | OK 1.00 |  | So who is doing this? |
| e2 | OK 1.00 |  | In a courthouse in Nebraska, federal prosecutors have been building the biggest case of its kind. |
| e3 | BAD 0.80 | ninety three → 93 | By February, 93 people had been charged. |
| e3b | BAD 0.81 | fifty four → 54; thirty one → 31 | It started with 54 in December 2025, then 31 more in January, then 6 more. |
| e4 | CHECK 0.95 | organisation → organization | The Justice Department links the case to a Venezuelan gang that the US government has designated a terrorist organization. |
| e5 | CHECK 0.92 | travelled → traveled | According to the indictments, the crews traveled in groups, with several vehicles, |
| e6 | OK 1.00 |  | They'd look at a bank or a credit union first. Where the machine stood. What kind of alarm it had. |
| e7 | OK 1.00 |  | Then, prosecutors allege, they opened the machine and put the malware on it. |
| e8 | CHECK 0.97 | dollars → ∅ | The losses to the banks in that case, so far, more than $6 million. |
| e8b | CHECK 0.97 | point → ∅ | and at least 1.7 million more that they tried to take and didn't get. |
| e9 | BAD 0.80 | a hundred thousand dollars → 100 000 | Each attempt, according to the Justice Department, cost the bank more than $100,000. |
| e10 | OK 1.00 |  | The charges include bank fraud, bank burglary, and damage to computers. |
| e11 | BAD 0.64 | twenty → 20; three hundred and thirty five → 335 | The maximum sentences run from 20 years to 335. |
| e11b | OK 1.00 |  | It isn't only Nebraska. Earlier this year, two men were arrested in Augusta, Maine, after what prosecutors call an attempted jackpotting. |
| e12 | OK 1.00 |  | None of this has been proven in court yet. These are charges every one of them is presumed innocent. |
| f1 | CHECK 0.90 | nineteen hundred → 1900 | So, as of the end of December, 1900 attacks in the United States since 2020, |
| f2 | BAD 0.81 | twenty → 20; dollars → ∅; ninety three → 93 | More than $20 million in a single year, 93 people charged in one case alone. |
| f3 | OK 1.00 |  | No customer accounts emptied. Just the machines. |
| f4 | OK 1.00 |  | And in Glendale, the men from the video. In the reports we found, nobody has been charged for it yet. |
| f5 | OK 1.00 |  | Somewhere, there's a selfie with a fan of banknotes, taken in front of a camera that recorded every second. |
| f6 | OK 1.00 |  | This is Siphon Files. Every claim in this video is sourced in the description. |
| h1 | OK 1.00 |  | So why is a trick from a 2010 conference still working? |
| h2 | OK 1.00 |  | Because the weakness isn't a bug in one machine, it's in how these machines are built. |
| h2b | CHECK 0.95 | service's → services | Back in 2018, the Secret Services advice was blunt. Machines still running Windows XP were the easiest targets. Update them. |
| h3 | OK 1.00 |  | The FBI's advice to banks reads almost like a list of what's been left open. |
| h4 | OK 1.00 |  | Locks you can't simply buy online. An alarm when the service door opens and nobody was due. |
| h5 | OK 1.00 |  | Sensors for vibration and heat. Cameras that keep their footage. |
| h6 | OK 1.00 |  | Encrypt the computer inside. Check every time it starts that it's still the computer the bank installed. |
| h7 | OK 1.00 |  | And if anything looks wrong, shut the machine down before it pays out. |
| h7b | OK 1.00 |  | Train the people who service the machines to notice when something is off. And tell the other banks what you've seen. |
| h8 | OK 1.00 |  | None of that is new technology. It's the same idea Barnaby Jack showed on stage. Don't trust whatever is talking to you. |
| h9 | OK 1.00 |  | If you ever see someone with the front of a cash machine open, and no bank van in sight, that's worth a call. |
| k1 | OK 1.00 |  | That same year, 2013, security researchers found something new on cash machines in Mexico. |
| k2 | CHECK 0.93 | ploutus → plautus | a piece of malware, they called it Plautus, after the Greek god of wealth. |
| k3 | OK 1.00 |  | Once it was on a machine, the cash mechanism answered to it instead of the bank. |
| k3b | OK 1.00 |  | A later version could be told to pay out by a text message, sent from a phone. |
| k4 | OK 1.00 |  | For almost five years after that, there wasn't a single confirmed case in the United States. |
| k5 | OK 1.00 |  | Then in January 2018, the US Secret Service sent a quiet warning to American banks. |
| k6 | OK 1.00 |  | The attacks had crossed the border. For the first time, cash machines in the United States had been emptied this way. |
| k6b | OK 1.00 |  | According to the warning, the crews dressed as ATM technicians. Nobody looks twice at a man fixing a cash machine. |
| k6c | OK 1.00 |  | To anyone walking past, the screen just said the machine was out of service. |
| k6d | BAD 0.85 | forty → 40; twenty three → 23 | And in earlier attacks, the alert said, the notes came out at 40 every 23 seconds. |
| k6e | OK 1.00 |  | The cash went into a large bag, then the technicians came back to collect their equipment. |
| k6f | OK 1.00 |  | In those first American cases, the Secret Service said, more than a million dollars was taken. |
| k7 | OK 1.00 |  | The method needed one thing the stage show didn't, somebody had to stand at the machine. |
| k8 | OK 1.00 |  | Which is exactly what the camera in Glendale shows. |
| k9 | OK 1.00 |  | Not a hacker in a dark room on the other side of the world. Two men in a car park with a key. |
| t1 | OK 1.00 |  | March this year. A bank in Glendale, Wisconsin. Two men pull up to its cash machine. |
| t2 | OK 1.00 |  | Neither of them puts in a card. Neither of them types a pin. |
| t3 | OK 1.00 |  | One of them opens the front of the machine with a key. The screen goes black. Then it starts again, as if nothing happened. |
| t4 | OK 1.00 |  | They drive away. About an hour later, they come back. |
| t5 | OK 1.00 |  | And the machine starts handing them money, stack after stack. One of them fans the notes out, and takes a selfie. |
| t5b | OK 1.00 |  | Two men, a key, and about an hour. |
| t6 | BAD 0.69 | a hundred and ten thousand dollars → 110 000 | Roughly $110,000. Nobody's account was touched. Nobody's card was stolen. |
| t6b | CHECK 0.94 | seven hundred → 700 | The FBI has a name for this, it calls it a new way to rob a bank. And last year, it happened more than 700 times. |

23 lines to look at

## Words heard with low confidence (p < 0.6)

| line | words |
|---|---|
| a5 | If@0.0s p0.46 |
| b3 | He@0.0s p0.59 |
| b4 | One@0.0s p0.34 |
| b7 | He@0.0s p0.50 |
| b7b | The@0.0s p0.60 |
| b8 | His@0.0s p0.47 |
| d10b | Which@0.0s p0.45 |
| e4 | that@2.7s p0.57, organization.@5.7s p0.49 |
| f2 | More@0.0s p0.59 |
| f3 | No@0.0s p0.54 |
| f4 | And@0.0s p0.32 |
| h2b | Services@1.5s p0.55 |
| h6 | every@2.1s p0.50 |
| h7 | And@0.0s p0.59 |
| k2 | a@0.0s p0.59 |
| k5 | in@0.3s p0.60 |
| k8 | Which@0.0s p0.47 |
| k9 | Not@0.0s p0.38 |
| t4 | They@0.0s p0.52 |
| t5 | And@0.0s p0.39 |
