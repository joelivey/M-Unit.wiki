I've noticed that, in the KID file, the version of MUMPS in use is determined by +$SY: 0 is Cache and 47 is GT.M .

Turns out that this only worked for part of our group. The other part - myself included - had PC's with $SY which started with a number (62xxxx in my case, which corresponded to the first 2 digits of my Window 10's Computer name). Fortunately it wasn't 47!

For now, I've changed the logic in our version so that 47 indicates GT.M, otherwise it's Cache.

Is there a better way of determining which version of MUMPS is running?

Thanks so much for developing this and sharing it with others.

Steve Graham

(jsgrahamus@yahoo.com)
