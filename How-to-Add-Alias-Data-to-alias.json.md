# How to Add Alias Data to alias.json  

## Overview  
This guide explains how to add alias data to the `alias.json` file in the `sc-data` repository.

## Steps to Add an Alias  

1. **Fork the Repository**  
   - Go to [sc-data](https://github.com/suttacentral/sc-data) and click "Fork" to create your copy.  

2. **Locate the File**  
   - Navigate to `additional-info/alias.json` in your forked repository.  

3. **Edit the File**  
   - Click the pencil (✏️) icon to edit `alias.json`.  
   - Follow the existing JSON structure to add new aliases. Example:  
```
  {
    "uid": "snp1.8",
    "alias": [
      "metta sutta",
      "karaniyametta sutta",
      "mettasutta",
      "discourse on loving-kindness",
      "慈经",
      "应作慈爱经",
      "慈心应作经",
      "慈爱应作经"
    ]
  },
   ```

4. **Submit Changes**  
   - Commit your changes with a descriptive message (e.g., "Add aliases for XYZ").  
   - Create a **Pull Request (PR)** to merge your changes into the main repository.  

## Guidelines  
- Use lowercase letters.  
- Keep aliases concise and relevant.  

For questions, discuss in the PR or open an issue.  

Thank you for contributing! 🚀