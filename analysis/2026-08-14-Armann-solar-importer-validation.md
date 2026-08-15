Part 1: Full LLM execution independently.

https://docs.google.com/document/d/1aB12GsbvZcbMH6CGKPPJgWYriuORvGCfN4rpXafiPtk/edit?usp=sharing



Comparison Table:

Input	Supplied text		Workbook

FC\_AMT	EUR 4,090,909.09	Same

S0\_in	1.1			1.156203032

F0\_in	1.0875			1.171275752

R\_USD	4.00%			3.71%

R\_FC	5.18%			2.39%

K\_PUT	1.1			1.156203032



What we see is a lot of difference in rounding, which can cause a difference. Overall, the workbook was far more accurate than putting information into a google gemini chat.



Hand Calculations



Forward Hedge = 4090909.09\*1.1712757520 = 4,791,582.620753386. This is the same as the workbook; Excel just rounds it, appearance-wise.

Money Market Borrow EUR today = 4090909.09   ÷   1.0242625856 = 3,994,004.220708303. Again, excel shows the number as rounded. As we can see from the comparison table though, the workbook still stores the decimals in the memory.

Money Market Convert to USD = 3994004.220675   ×   1.1562030315 = 4,617,879.78776823

Money Market invest USD = 4617879.787928   ×   1.0376152782 = 4,791,582.620845069

Upfront Premium = 0.02   ×   4090909.09 = 81,818.1818





Retrospective:



I think it did a pretty good job. There definitely were some issues initially when this model was built, though. I notice that the LLM's that I used don't seem to be 100% of the way there on getting all the equations in a workbook correct, or deciding to round early. With those issues I ran into earlier, it actually would output that it passed all validation, but there were discrepancies that it chose to ignore. In another spec, I think there would need to be more specific energy placed on making sure every box has a value, one that Excel returns, not just something that has been input. The front page of the workbook vs the workbook itself kind of contradicted itself with that one.  

