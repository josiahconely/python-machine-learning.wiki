##### Heading level 5	

```python
#part 1
num = 100
end = 500
while num < 500:
    num_str = str(num)
    if int(num_str[0]) %2 == 1:
        if int(num_str[1]) % 2 == 1:
            if int(num_str[2]) % 2 == 1:
                print (num)
    num +=1
```
result: 
111
113
115
117
119
131
133
135
137
139
151
153
155
157
159
171
173
175
177
179
191
193
195
197
199
311
313
315
317
319
331
333
335
337
339
351
353
355
357
359
371
373
375
377
379
391
393
395
397
399

```python
#part 2
alist = ["1", "4", "0", "6", "9"]
num_list = []
for str_num in alist:
    num_list.append(int(str_num))
print (sorted(num_list))
```
result:
[0, 1, 4, 6, 9]

```python
#part 3
filename = input("enter a file name")
infile = open(filename, "r")
line = infile.readline()
while line != "":
    num_char = len(line)
    num_words = len(line.split( " "))
    print ("number of words: ", num_words)
    print ("number of letters: ", num_char)
    line = infile.readline()
```
I created a txt file that had the following text:<br>
Hello world <br>
bye<br>

result:<br> 
enter a file nametest.txt<br> 
number of words:  2<br> 
number of letters:  12<br> 
number of words:  1<br> 
number of letters:  3<br> 

