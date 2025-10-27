"""
random_quote.py — Get a random motivational quote.
Perfect small project for Hacktoberfest beginners!
"""

import requests

def get_random_quote():
    """Fetch a random quote from a public API."""
    url = "https://api.quotable.io/random"
    try:
        response = requests.get(url, timeout=5)
        response.raise_for_status()
        data = response.json()
        print(f'\n💬 "{data["content"]}" — {data["author"]}\n')
    except requests.exceptions.RequestException as e:
        print("⚠️ Could not fetch quote:", e)

if __name__ == "__main__":
    get_random_quote()
