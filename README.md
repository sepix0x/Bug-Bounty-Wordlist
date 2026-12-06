# Bug Bounty Wordlists

A curated collection of wordlists for web content discovery and DNS brute-forcing during authorized bug bounty and penetration testing.

## Structure

.
├── web/                    # Web fuzzing / content discovery
│   ├── aspx.txt
│   ├── camellists.txt
│   ├── dates.txt
│   ├── fastparams.txt
│   ├── juicy.txt           # This is one of best wordists for web fuzzing that you can use.
│   ├── mustfuzz.txt
│   ├── mustfuzz1-5.txt
│   ├── params.txt
│   └── wordpress/          # WordPress-specific paths
├── dns brute-force/        # DNS subdomain brute-forcing
│   ├── fastdns1-2.txt
│   ├── oneto1-4
│   ├── semifastdns.txt
│   ├── slow1-11.txt
│   └── ultrafastdns.txt
├── 1to3digits … 6digits.txt  # Numeric sequences (subdomain / ID fuzzing)
├── 2letters.txt
├── german.txt
├── spanish.txt
├── tld.txt
├── useragents.txt
├── ports.txt
└── small*.txt

## Disclaimer

For **authorized security testing only**. Only use these lists against systems you have explicit permission to test. I am not responsible for misuse.
