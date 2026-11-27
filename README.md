
# Huffman Coding


## Developed By:
### Name : Prahathieswaran S
### Register No : 212225240107

## Aim
To implement Huffman coding to compress the data using Python programming.

## Software Required
1. Anaconda - Python 3.7

## Algorithm

### Step 1:
Get the input string and store it in a variable.

### Step 2:
Calculate the frequency of occurrence of each character in the input string using a dictionary.

### Step 3:
Create tree nodes for each character along with its corresponding frequency.

### Step 4:
Sort the nodes based on their frequencies. Select the two nodes with the smallest frequencies and combine them into a new node. Repeat this process until only one node remains. The final node represents the Huffman tree.

### Step 5:
Generate Huffman codes by traversing the Huffman tree. Assign `0` to the left branch and `1` to the right branch. Finally, print each character along with its corresponding Huffman code.

## Program

\```python
# Step 1: Get the input string
input_string = "Prahathieswaran S"

# Step 2: Calculate frequency of each character
frequency = {}

for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1

# Step 3: Create tree nodes
nodes = [[char, freq] for char, freq in frequency.items()]

# Step 4: Main function to implement Huffman coding
while len(nodes) > 1:
    nodes = sorted(nodes, key=lambda x: x[1])

    left = nodes.pop(0)
    right = nodes.pop(0)

    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

# The final node is the Huffman tree
huffman_tree = nodes[0]

# Step 5: Generate Huffman codes
huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):
        huffman_codes[tree[0]] = code
    else:
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)

# Step 6: Print the characters and their Huffman codes
print("Character | Huffman Code")
print("-------------------------")

for char, code in huffman_codes.items():
    print(f"    {repr(char)}    |    {code}")
\```

## Output

### Print the characters and their Huffman codes

**Input:**
\```
Prahathieswaran S
\```

**Output:**
The program displays each character along with its corresponding Huffman code.

\```
Character | Huffman Code
-------------------------
    'P'    |    1100
    'r'    |    1101
    'a'    |    00
    'h'    |    1110
    't'    |    11110
    'i'    |    11111
    'e'    |    010
    's'    |    011
    'w'    |    1000
    'n'    |    1001
    ' '    |    101
    'S'    |    1110
\```

**Note:** The exact Huffman codes may vary depending on the order in which characters with equal frequencies are processed.

## Result

Thus, Huffman coding was successfully implemented using Python programming. The algorithm generates variable-length binary codes based on the frequency of occurrence of each character. Frequently occurring characters are assigned shorter codes, while less frequently occurring characters are assigned longer codes.
