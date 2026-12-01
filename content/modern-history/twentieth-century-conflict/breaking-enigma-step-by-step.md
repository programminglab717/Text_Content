# Breaking Enigma, Step by Step

An Enigma machine looks like a typewriter that has been packed into a wooden box by someone in a hurry. There is a keyboard, and above it a panel of letters that light up. Behind a hinged lid sit three or more toothed wheels, each wired internally so that a current entering at one point leaves at another. On the front, a plugboard with pairs of sockets and short cables lets the operator swap letters before and after they pass through the wheels. Press a key and a lamp glows: that letter is the encrypted version of the one you pressed. Press the same key again and a different lamp lights, because the wheels have moved.

The German armed forces used versions of this machine throughout the Second World War, and they had good reasons to trust it. The number of possible settings was astronomically large. Yet Polish, British, and American codebreakers read large quantities of Enigma traffic for most of the war, and the intelligence they produced shaped campaigns on land, at sea, and in the air. How they did it is a story of mathematics, captured documents, and above all the exploitation of human habits.

## How the Machine Scrambled Letters

The heart of Enigma was a set of rotors. Each rotor had twenty-six contacts on each side, and internal wiring connecting them in a scrambled order. When a key was pressed, current passed from the keyboard through the plugboard, then through the rotors from right to left, into a fixed reflector at the end that sent it back through the rotors along a different path, back through the plugboard, and finally to a lamp.

Before each letter was enciphered, the rightmost rotor stepped forward one position. After a full turn, it kicked the middle rotor forward a step, rather like an odometer. Because the rotors kept moving, the substitution changed with every keystroke, so the same letter in the plaintext would almost never encrypt the same way twice in a row.

The reflector made the machine convenient to use, because encryption and decryption were the same operation. An operator receiving a message set his machine to the same starting position and typed the ciphertext, and the plaintext lit up. But the reflector also created a weakness: no letter could ever be enciphered as itself. A could become any letter except A. This sounds trivial. It turned out to be important.

The daily key specified which rotors to use and in what order, the setting of the alphabet ring on each rotor, the plugboard connections, and the starting positions. Each message also had its own individual starting position chosen by the operator and transmitted in enciphered form at the start of the message.

## The Polish Breakthrough

The first person to break Enigma was Marian Rejewski, a young mathematician working for the Polish Cipher Bureau, in the early 1930s. Poland had more reason than anyone to fear Germany and had recruited mathematics students from the university at Poznań to study the problem.

Rejewski's attack exploited the way German operators of that period sent message keys. Each operator enciphered his chosen three-letter message key twice at the beginning of each message, to guard against transmission errors. That meant the first six letters of every message sent on a given day were related in a fixed way: the first and fourth letters were encryptions of the same plaintext letter, and likewise the second and fifth, and the third and sixth. Collecting many messages from a single day, Rejewski could build up patterns, which mathematicians call permutations, describing how the machine transformed letters at those six positions. Using the theory of permutations, and helped by documents supplied by French intelligence from a German informant, he was able to reconstruct the wiring of the rotors themselves.

With the wiring known, the Poles could build replica machines, and they devised techniques to recover daily keys, including a catalog of the patterns produced by each rotor setting and, later, electromechanical devices they called bomby that searched through rotor positions automatically. Colleagues Jerzy Różycki and Henryk Zygalski contributed further methods, including perforated sheets that Zygalski designed for finding the settings.

As war approached, the Germans increased the complexity of their procedures and added more rotors to choose from, stretching Polish resources beyond their limits. In July 1939, a few weeks before the invasion of Poland, the Polish codebreakers met their British and French counterparts near Warsaw and handed over everything they had, including replica machines. It was one of the most consequential intelligence gifts of the century.

## Bletchley Park and the Bombe

The British codebreaking organization had moved to Bletchley Park, a country house north of London. Among the mathematicians recruited there were Alan Turing and Gordon Welchman. When the Germans stopped double-enciphering message keys in 1940, the Polish method no longer worked, and Bletchley needed a new approach.

The answer was the crib. A crib is a guessed fragment of plaintext. German military messages were often highly formulaic: weather reports with predictable headings, routine status messages, standard forms of address, and signatures. A codebreaker who knew a particular unit sent a weather report every morning at the same time could make a good guess that certain words appeared in it.

Suppose you guess that a stretch of ciphertext corresponds to a particular German word. First, you can slide the guessed word along the ciphertext and discard any position where a letter would be enciphered as itself, since Enigma never did that. This eliminates many alignments at once. Once a plausible alignment is found, each pair of plaintext and ciphertext letters gives you a constraint linking two letters at a specific rotor position. Linking these constraints together forms what Bletchley called a menu, a network of letter relationships that must all hold simultaneously.

Turing designed a machine, the bombe, to test those constraints mechanically. It contained banks of drums that imitated Enigma rotors, wired together according to the menu. For each possible rotor position, the bombe tested whether there was any plugboard arrangement consistent with the menu. Most positions produced a logical contradiction and could be rejected immediately. When the bombe found a position without a contradiction, it stopped, and the operators tested that candidate setting by hand on a replica Enigma. Welchman added an improvement called the diagonal board, which exploited the symmetry of the plugboard connections and made the bombe far more efficient.

Bombes were built in large numbers, staffed in large part by members of the Women's Royal Naval Service, and ran around the clock. The daily race was to recover the key early enough for the intelligence to be useful.

## The Naval Problem

The German navy used Enigma with tighter procedures than the army and air force, and it proved much harder to break. Naval operators chose message settings from printed tables rather than inventing them, and the navy used additional rotors. Breaking into naval traffic depended heavily on capturing documents, such as key tables and codebooks, from weather ships and U-boats. In May 1941 a British boarding party recovered material from the submarine U-110 before it sank.

In February 1942 the U-boat fleet introduced a machine with a fourth rotor, and Bletchley lost its ability to read U-boat traffic for most of that year, a period that coincided with heavy Allied shipping losses. Material recovered from the sinking U-559 in late 1942 helped restore access, and new high-speed bombes, many built in the United States, enabled the Allies to keep reading the traffic through the critical months of 1943, when the Battle of the Atlantic turned in their favor.

## Beyond Enigma

Enigma was not the only target. The German high command used a different machine, made by Lorenz, for teleprinter messages between the highest headquarters. Bletchley codenamed this traffic Tunny. Without ever seeing the machine, the mathematician Bill Tutte worked out its logical structure from intercepted messages, after an operator made the mistake of sending two long messages using the same settings. Breaking Tunny traffic routinely required immense amounts of statistical counting, and the engineer Tommy Flowers designed and built Colossus, an electronic machine using large numbers of vacuum tubes, which began working in early 1944. It is now regarded as one of the first programmable electronic computers.

In the Pacific, American codebreakers broke the Japanese diplomatic cipher machine the Americans called Purple, producing intelligence they labeled Magic, and US Navy cryptanalysts made progress against the Japanese naval code JN-25, which was crucial to the victory at Midway.

## What Breaking Codes Was Worth

The intelligence derived from these efforts was given the codename Ultra by the British and distributed under elaborate security, often disguised as coming from other sources. Commanders were sometimes forbidden to act on it unless a cover story, such as a reconnaissance flight, could explain how the enemy might have been discovered.

The secret was kept for decades. Not until the 1970s did the general public learn that Enigma had been broken, and the full story of the Polish contribution, of Colossus, and of the thousands of people who worked at Bletchley emerged only gradually after that. Estimates of how much Ultra shortened the war vary widely and cannot be proven. What can be said is that it gave Allied commanders an unusually clear view of their enemy's intentions at many decisive moments, and that it was built not on an unbreakable flaw in the machine but on patient exploitation of the ways tired, routine-bound human beings used it.
