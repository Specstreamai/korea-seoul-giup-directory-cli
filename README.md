# Korea Seoul Hospitals Directory CLI

Open source MIT Python CLI and 50 row zero PII CSV sample from the live SpecStream `kr-giup-lists` catalog, covering **654 verified records** in the full dataset.

* **Full downloadable CSV dataset (654 rows, $15 to $99 instant export):** [https://specstream.ai/data/kr-giup-lists/seoul-hospitals-giup](https://specstream.ai/data/kr-giup-lists/seoul-hospitals-giup)
* **Browse all kr giup lists datasets:** [https://specstream.ai/data/kr-giup-lists](https://specstream.ai/data/kr-giup-lists)
* **Live API and MCP server ($2 free credit, no card required):** [https://specstream.ai/app](https://specstream.ai/app)

## Usage

```bash
python3 cli.py --limit 10
python3 cli.py --search tech --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "Korea Seoul Hospitals Directory CLI" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `기업명` | Structured field from the live SpecStream kr giup lists dataset |
| `업종` | Structured field from the live SpecStream kr giup lists dataset |
| `도시` | Structured field from the live SpecStream kr giup lists dataset |
| `지역` | Structured field from the live SpecStream kr giup lists dataset |
| `웹사이트` | Structured field from the live SpecStream kr giup lists dataset |
| `운영 상태` | Structured field from the live SpecStream kr giup lists dataset |
| `신뢰도` | Structured field from the live SpecStream kr giup lists dataset |
| `Source` | Structured field from the live SpecStream kr giup lists dataset |

## License

* CLI code: MIT License
* 50 row open sample CSV: CC BY 4.0 (attribution to SpecStream at https://specstream.ai/data/kr-giup-lists)
