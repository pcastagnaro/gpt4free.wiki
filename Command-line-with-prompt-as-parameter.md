# Create the Python file
Let's call it as `gpt4free.py`

````

import argparse
from g4f.client import Client


def main():
  parser = argparse.ArgumentParser(description="Get chat completion with user prompt")
  parser.add_argument("prompt", type=str, help="The user prompt to complete")
  args = parser.parse_args()

  client = Client()
  response = client.chat.completions.create(
      model="gpt-3.5-turbo",
      messages=[{"role": "user", "content": args.prompt}]
  )
  print(response.choices[0].message.content)


if __name__ == "__main__":
  main()

````

# Execute the python file
`python gpt4free.py "Here your prompt"`