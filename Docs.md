# Documentation for Mind Stack
Welcome to the documentation for Mind Stack.

This document provides all the information to make working with the project easy and approachable.

If you find anything missing or broken open a new issue and we will correct it.

## Worflow
- [[The full process]]

## Development
Development for Mind Stack depends on the feature/s and functionality you want to implement. Take a look at existing code to see if something matches your needs or if not click the links for the development specific article you need:

### Adapters
- [[Development|Adapter Development]]
- Existing adapters
    - [Linked from docs](https://github.com/Truemedia/mindstack#adapters)
    - [Tagged on npm](https://www.npmjs.com/search?q=mindstack%20adapter)

### Characters
- [[Development|Character Development]]

### Lexicon
- [[Development|Lexicon development]]
- Existing lexicon
    - [Linked from docs](https://github.com/Truemedia/mindstack#lexicon)
    - [Tagged on npm](https://www.npmjs.com/search?q=mindstack%20lemme-lex)

### Payment providers
- [[Development|Payment provider development]]
- Existing payment providers
    - [Linked from docs](https://github.com/Truemedia/mindstack#payment-providers)
    - [Tagged on npm](https://www.npmjs.com/search?q=payment-provider%20abstraction)

### Skillsets
- [[Development|Skillset development]]
- Existing skillsets
    - [Linked from docs](https://github.com/Truemedia/mindstack#skillsets)
    - [Tagged on npm](https://www.npmjs.com/search?q=mindstack%20skillset) 

## Troubleshooting
### Unable to run tensorflow
If you get an error regarding AVX drivers it means your using a newer version of tensorflow which only works on newer intel chips (yeh so much for open source). You can still use the older version to get the same results simply do:
```bash
pip install tensorflow==1.5
```