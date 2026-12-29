There is more than 0 and 1. Their is -1, 0 and 1 **Trinary**..

The discovery of the -1:

I discovered the -1 by adding 1 to 2147483647 which is stored with binary mask 1 in 32 bit format: 2147483647
Stored like binary is :

2147483647 = 2147483647(int) = 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

The number 2147483648 with binary mask 1 in 32 bit format is stored in an "int" like -2147483648:

2147483648 = -2147483648 = -1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0

The -1 at the most significant bit is hendling the number -2147483648 which is equal to 2147483647(int) + 1 flipped to negative ..

mask 1 : 4294967295 = -1 = -1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

mask 1 : 4294967296 = 0 = 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0

Why we don't use the mask minus one (-1) entering a **new technology** of Information Engineering Called **Trinary** .

We can represent an int in 32 bit format with the following function:

The line of bits of ints:

![trinary_model](trinary_model.png)
![running research about trinary by h1t8rel](running_research_about_trinary_by_h1t8re.png)
