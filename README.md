usage: markov_text_generator_improved.py [-h] [--corpus CORPUS] [--order {1,2}] \
[--seed SEED] [--n N] [--temperature TEMPERATURE] \
[--sentences SENTENCES] [--random-seed RANDOM_SEED]


Generate text using an improved Markov chain.


options:
-h, --help show this help message and exit
--corpus CORPUS Path to a .txt corpus file
--order {1,2} Order of the Markov chain (1 or 2). Default: 2
--seed SEED Optional starting phrase (>= order words recommended)
--n N Number of tokens to generate (default: 80)
--temperature TEMPERATURE
Sampling temperature (0+). Lower=more conservative; higher=more random.
--sentences SENTENCES Stop after this many complete sentences (.,!,?).
--random-seed RANDOM_SEED
Set RNG seed for reproducibility
