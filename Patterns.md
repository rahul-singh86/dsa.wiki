Welcome to the dsa wiki!
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-US style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr;border-width:100%'>

<div style='direction:ltr;margin-top:0in;margin-left:0in;width:11.909in'>

<div style='direction:ltr;margin-top:0in;margin-left:0in;width:11.909in'>

<div style='direction:ltr'>



Sno | Questions | Techniques
-- | -- | --
1 | Merge Sorted   Arrays | Use Merge Function   of Merge Sort  I and j pointer in both   arrays and place in third array
2 | Remove Duplicate   From Array maintain relative Order | Use Two pointers I   and j and then compare elements copy left if they are not equal
3 | Count Frequency of   Elements in Array | Use HashMap or   LinkedHashMap if Order Matters
4 | TwoSum to find   Indices without Sorting | Use   HashMap[element,indices] find target-arr[i] and see if it exists and return   indices
5 | Array find Min and   Max Element in Least Comparison | Used Integer.MIN   and Integer.Max to cmpare in o(n) time with 2 functions help
6 | Remove Duplicates | Use Two Pointers   from Right and move towards left so target is shifted towards right
7 | Search Insert   Position in Sorted Array | Use Binary Search   and return left+1 index
8 | Kadane Algo Max   SubArray | Maintain sum and   max Sum and make sum as 0 if it goes less then 0
9 | Plus One | Use % and /   Operator and start from last also make sure when u reverse if 0 is in front   remove it. Use ArrayList and then convert to Array
10 | Find Non Duplicate   Element | Use Xor Operation   Everything will xor to 0 except non duplicate Element
11 | CountPrimes | Write Function to   Detect Prime Numbers .Iterate through Array and check if each no is Prime or   not
12 | Contain Duplicates | Sort the Array and   Find if I and i+1 is same. Use loop till < arr.length-1 so I will move   till second last and last
13 | Third Largest   Number | Use Three Pointers   first assigned to first Element and second and thrid to Min Value. Start   Assigning third,sec,first if first<a[i]
14 | EvenOddCount | If 2&1 is done   it returns 0 and if 3&1 is done it returns 1 . Try this and find how many   Odd Even Exist
15 | MoveZeroes | Use 2 pointers   i=-1 and j=0 and compare and swap as 0 is coming to right.
16 | Rotate Arrays | Take First Item in   Temp move all items to left(copy) replace last time with temp and do it k   times
17 | Longest Non   Adjacent Sum | Use Inclusive till   first element and exclusive as previous element   newinclusive=Math.max(oldinclusive,exclusive+arr[i])
18 | ProductOfArrayExceptItself | Use   LeftArray(First Element as 1 and Product of all element from left) and   RightArray(Last as 1) and Prodt of Al element
19 | MaxProductSubArray | DP Problem ,   temp1=arr[i]*MaxProd, temp2=arr[i]*MinProd,max=Math.max(temp1,temp2)   max=Math.max(arr[i],max)…
20 | MaxHourGlass | Loop the Array sum   such that Loop Runs till R-2 and C-2 and returns sum
21 | MaxJump | Element at index =   arr.length - indexval-1 then jump is possible.Maintain Prev Index also and   see if jumpindex-previndex>=arr[previndexval]
22 | MaxSumCircularSubArray | Use Kadane Algo.   Then negate all elements . Add Kadane in this and find minSum and add in   total sum of orginal to get sum.
23 | BackTrack   Combinartions of 123 all | Start loop i=index   where index=0,Use Swap Function to swap(arr, i, index) then permute(arr,I,   index+1) then swapback. If index=arr.length print result
24 |   |  



</div>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

<p style='margin:0in;font-family:Calibri;font-size:11.0pt'>&nbsp;</p>

</div>

</div>

</div>

<!--EndFragment-->
</body>

</html>
