I was hendling a automated conversion of number's untill I got 31 bit's at one and the last one at 0 when I added one to that number I got minus one and all zero's .. Entering at our's the minus one bit .. I have made it a mask starting each bit with mask one to be a number like 2147483647 is one bit with mask minus one ..

2147483647 = 2147483647(int) = 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
                   +1
2147483648 = -2147483648 = -1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0

The -1 at the most significant bit is hendling the number -2147483648 which is equal to 2147483647(int) + 1 flipped to negative ..

mask 1 : 4294967295 = -1 = -1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

mask 1 : 4294967296 = 0 = 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0

We can represent an int in 32 bit format with the following function:

The line of bits of ints:

![trinary_model](trinary_model.png)
![running research about trinary by h1t8rel](running_research_about_trinary_by_h1t8re.png)
