# Bug Bounty Wordlists

A curated collection of wordlists for web content discovery and DNS brute-forcing during authorized bug bounty and penetration testing.

## Structure

```
.
├── web/                    # Web fuzzing / content discovery
│   ├── aspx.txt
│   ├── camellists.txt
│   ├── dates.txt
│   ├── fastparams.txt
│   ├── juicy.txt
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
```

## Usage

```bash
# Web content discovery (ffuf)
ffuf -u https://target.com/FUZZ -w web/mustfuzz.txt -mc 200,204,301,302,403

# DNS brute-force (dnsx / shuffledns)
dnsx -d target.com -w "dns brute-force/fastdns1.txt" -resp

# Parameter fuzzing
ffuf -u 'https://target.com/endpoint?FUZZ=test' -w web/params.txt -mc all -fs 0
```

Speed tiers in `dns brute-force/`: `fastdns` → `semifastdns` → `oneto`/`slow`/`ultrafastdns`, pick based on resolver capacity and target rate limits.

## Disclaimer

For **authorized security testing only**. Only use these lists against systems you have explicit permission to test. The author is not responsible for misuse.
