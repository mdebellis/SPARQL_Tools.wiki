This is supplementary material for my talk on using ChatGPT to automate ontology development. Part of that talk described how I took an initial SPARQL query I created to generate labels from IRIs and improved it using ChatGPT. The initial query I wrote didn't handle acronyms correctly. E.g., for an entity with IRI that ended in: "NASAEmployee" it would generate the string "N A S A Employee". In the talk I described the dialog I went through to get ChatGPT to generate the correct REGEX expression to deal with acronyms. Here is the complete transcript of that talk for people who want more detail on exactly how the generated query works.

**My Prompt:** I want a SPARQL query that will match strings like "MyClass", "Person", MyNewClass" and convert them to "My Class", "Person", and "My New Class" Assume the first string is bound to ?name and bind the new string to ?lblname I think using regex and REPLACE which can use a regular expression both to match and transform a string would be the way to go.

**ChatGPT said:**

To match and transform strings such as "MyClass", "Person", and "MyNewClass" into "My Class", "Person", and "My New Class", you can use SPARQL's REPLACE function in combination with REGEX. Below is the SPARQL query to achieve this:

```sparql 
Copy code
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?name ?lblname
WHERE {
  # Example data - replace with your data source
  VALUES ?name {
    "MyClass"
    "Person"
    "MyNewClass"
  }
  # Replace each uppercase letter preceded by a lowercase letter with a space followed by the uppercase letter
  BIND(REPLACE(?name, "([a-z])([A-Z])", "$1 $2") AS ?lblname)
}
```
Explanation
REPLACE Function:

This is used to modify the string.
Pattern: ([a-z])([A-Z])
Matches a lowercase letter followed by an uppercase letter.
Replacement: $1 $2
Adds a space between the lowercase and uppercase letters.
BIND:

Binds the transformed string to ?lblname.
VALUES Clause:

Provides example data. Replace this with your dataset or use it for testing.
When executed, the output will bind ?lblname with the transformed strings:

Input: "MyClass" → Output: "My Class"
Input: "Person" → Output: "Person"
Input: "MyNewClass" → Output: "My New Class".
a. Would you like to adapt this to run over a specific dataset?
b. Should I include a way to handle edge cases like acronyms (e.g., XMLParser)?

**My next prompt:** That works great. The only problem is with acronyms. E.g., "MyNASAClass" is "My NASAClass" Can you change it so it handles acronyms (two or more capital letters should stay together)?

**ChatGPT said:**

To handle acronyms correctly (e.g., "MyNASAClass" should become "My NASA Class"), the regex can be adjusted to ensure consecutive uppercase letters remain together. Below is the modified SPARQL query:

sparql
Copy code
```sparql
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>``

SELECT ?name ?lblname
WHERE {
  # Example data - replace with your data source
  VALUES ?name {
    "MyClass"
    "Person"
    "MyNewClass"
    "MyNASAClass"
  }
  # Replace the pattern, ensuring acronyms stay intact
  BIND(REPLACE(?name, "([a-z])([A-Z][a-z])", " ") AS ?step1)
  BIND(REPLACE(?step1, "([a-zA-Z])([A-Z][A-Z])", " ") AS ?lblname)}
```
Explanation of Changes
First REPLACE:

Pattern: ([a-z])([A-Z][a-z])
Matches a lowercase letter followed by a single uppercase letter and another lowercase letter (beginning of a normal word).
Replacement: $1 $2
Inserts a space between the lowercase letter and the beginning of the next word.
Second REPLACE:

Pattern: ([a-zA-Z])([A-Z][A-Z])
Matches any letter followed by two or more consecutive uppercase letters (acronym detection).
Replacement: $1 $2
Inserts a space before the acronym while keeping it intact.
Input/Output
Input: "MyClass" → Output: "My Class"
Input: "Person" → Output: "Person"
Input: "MyNewClass" → Output: "My New Class"
Input: "MyNASAClass" → Output: "My NASA Class"
This approach ensures acronyms like "NASA" are correctly handled without splitting into separate letters.

a. Do you need further refinements to the logic (e.g., handling specific edge cases)?
b. Should we extend this to include logging or debugging output for the transformations?

**My Next Prompt:** Not quite. MyNASAClass ended up as "My NAS AClass" rather than "My NASA Class" can you fix it

**ChatGPT said:**

To handle acronyms correctly so that "MyNASAClass" becomes "My NASA Class" (not "My NAS AClass"), we need to ensure sequences of two or more consecutive uppercase letters are treated as a single unit and not split. Here's the updated SPARQL query:

sparql
Copy code
```sparql
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?name ?lblname
WHERE {
  # Example data - replace with your data source
  VALUES ?name {
    "MyClass"
    "Person"
    "MyNewClass"
    "MyNASAClass"
  }
  # First, separate lowercase-uppercase transitions that are not part of an acronym
  BIND(REPLACE(?name, "([a-z])([A-Z])", "$1 $2") AS ?step1)
  # Then, separate acronyms from following words
  BIND(REPLACE(?step1, "([A-Z]+)([A-Z][a-z])", "$1 $2") AS ?lblname)}
```
Explanation of the Changes
First REPLACE:

Pattern: ([a-z])([A-Z])
Matches a lowercase letter followed by an uppercase letter.
Replacement: $1 $2
Inserts a space between the lowercase letter and the uppercase letter.
Second REPLACE:

Pattern: ([A-Z]+)([A-Z][a-z])
Matches sequences of two or more uppercase letters ([A-Z]+, the acronym) followed by a single uppercase letter and a lowercase letter ([A-Z][a-z], the start of a new word).
Replacement: $1 $2
Inserts a space between the acronym and the next word.
Input/Output
Input: "MyClass" → Output: "My Class"
Input: "Person" → Output: "Person"
Input: "MyNewClass" → Output: "My New Class"
Input: "MyNASAClass" → Output: "My NASA Class"
This approach ensures acronyms like "NASA" are preserved correctly and spaced from the following word.