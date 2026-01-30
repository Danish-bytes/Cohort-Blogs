# How DNS Resolution Works

**To publish the article on Hashnode (or) similar platform covering the following:**

## Topics to cover

1. What is DNS and why name resolution exists

1. What is the dig command and when it is used

1. Understanding dig . NS and root name servers

1. Understanding dig com NS and TLD name servers

1. Understanding dig google.com NS and authoritative name servers

1. Understanding dig google.com and the full DNS resolution flow

## Suggestions
1. Start with a brief explanation of DNS as the internet’s phonebook

1. Introduce dig as a diagnostic tool to inspect DNS resolution

1. Explain how DNS resolution happens in layers: root → TLD → authoritative

1. Walk through each dig command in order to build a mental model

1. Explain what NS records represent and why they matter

1. Highlight how recursive resolvers use this information behind the scenes

1. Connect the output of dig google.com to real-world browser requests

1. Keep explanations practical and system-design oriented

## Diagram Ideas

1. DNS hierarchy: Root → TLD → Authoritative servers

1. Step-by-step DNS resolution flow for google.com

1. Recursive resolver interaction with name servers

1. Mapping dig commands to DNS lookup stages