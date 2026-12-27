# Proxy Scraper and Checker

[![Tests](https://github.com/iw4p/proxy-scraper/actions/workflows/tests.yml/badge.svg)](https://github.com/iw4p/proxy-scraper/actions/workflows/tests.yml)
[![Downloads](https://static.pepy.tech/badge/proxyz)](https://pepy.tech/project/proxyz)
[![Support me on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20my%20work-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/nimaakbarzadeh)

Scrape more than 1K HTTP - HTTPS - SOCKS4 - SOCKS5 proxies in less than 2 seconds.

A pair of command-line tools for collecting public HTTP, HTTPS, SOCKS4, and SOCKS5 proxies, then checking which proxies respond.

## Get started

Install the package from PyPI:

```bash
python -m pip install proxyz
```

Collect HTTP proxies and check the results:

```bash
proxy_scraper -p http -o output.txt
proxy_checker -p http -l output.txt -s google.com
```

The checker updates the list file in place, keeping only proxies that respond to the check.

## Choose a proxy type

The scraper accepts `http`, `https`, `socks4`, and `socks5`. Use `socks` to collect both SOCKS4 and SOCKS5 proxies into one list.

The checker accepts `http`, `https`, `socks4`, or `socks5`. When checking SOCKS proxies, choose one version at a time; a combined `socks` list can contain both.

```bash
proxy_scraper -p socks4 -o socks4.txt
proxy_checker -p socks4 -l socks4.txt -s google.com
```

Sources include [spys.me](https://spys.me), [ProxyScrape](https://proxyscrape.com), [GeoNode](https://proxylist.geonode.com), [proxy-list.download](https://www.proxy-list.download), [sslproxies.org](https://sslproxies.org), [free-proxy-list.net](https://free-proxy-list.net), [us-proxy.org](https://us-proxy.org), [socks-proxy.net](https://socks-proxy.net), [LunaProxy](https://freeproxy.lunaproxy.com), and community-maintained lists on GitHub. Availability and formats may change as these sources evolve.

## Command options

### `proxy_scraper`

- `-p`, `--proxy`: Proxy type to collect (required).
- `-o`, `--output`: Output file (default: `output.txt`).
- `-v`, `--verbose`: Print progress details.
- `-h`, `--help`: Show all options.

### `proxy_checker`

- `-p`, `--proxy`: Proxy type to check (default: `http`).
- `-l`, `--list`: Proxy list file (default: `output.txt`).
- `-s`, `--site`: URL to check against (default: [https://google.com/](https://google.com/)).
- `-t`, `--timeout`: Timeout in seconds (default: `20`).
- `-r`, `--random_agent`: Use a random user agent for each proxy.
- `-v`, `--verbose`: Print check details.
- `-h`, `--help`: Show all options.

## Run from source

Clone the repository, install its dependencies, then run either script:

```bash
git clone https://github.com/iw4p/proxy-scraper.git
cd proxy-scraper
python -m pip install -r requirements.txt
python proxyScraper.py -p http -o output.txt
python proxyChecker.py -p http -l output.txt -s google.com
```

## Responsible use

These tools collect public proxies. Their availability and behavior can change without notice. Public proxies are operated by third parties and may monitor or alter traffic; do not send them passwords, personal information, or other sensitive data. Use them only where you have permission.

## Contributing

Bug reports, ideas, and pull requests are welcome. For larger changes, open an issue first so the approach can be discussed. The [contributing guide](CONTRIBUTING.md) explains the development and review workflow. Feel free to submit issues and enhancement requests or contact me via [vida.page/nima](https://vida.page/nima).

## Star history

[![Star history chart](https://api.star-history.com/svg?repos=iw4p/proxy-scraper&type=Date)](https://star-history.com/#iw4p/proxy-scraper&Date)

## License

This project is distributed under the [MIT License](LICENSE).
