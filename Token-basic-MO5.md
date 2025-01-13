## File structure

> See [pulkomandy's page about token format](http://pulkomandy.tk/wiki/doku.php?id=documentations:basic_internals).

The file is made of a file header, a collection of lines, and a termination null pointer.

* **File header** : `0xFF` followed by the length of the file body (16bits value, excluding the 3 bytes headers)
* **Line of code** : pointer to the next line (16 bits address, the first lines starts at `0x2504`) ; line number (16 bits value) ; null terminated tokenized line.
* **Null pointer** : 16bits value of `0x0000`

## Tokens

Source : "Clés pour MO5" by Gilles Blanchard, pp33-34

![image](https://user-images.githubusercontent.com/5870528/194740265-36694c97-797b-477a-9f12-49dcec901b1e.png)

![image](https://user-images.githubusercontent.com/5870528/194740282-657622e6-026c-4970-817f-74d4cef23d90.png)

> Some tokens need a `:` before when the line is not blank :
>
> * `ELSE`
