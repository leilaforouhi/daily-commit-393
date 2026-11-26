import csv
from pathlib import Path

def analyze_csv(filename):
    path = Path(filename)

    if not path.is_file():
        print("File not found.")
        return

    try:
        with path.open(
            "r",
            encoding="utf-8-sig",
            newline=""
        ) as file:
            reader = csv.DictReader(file)

            if not reader.fieldnames:
                print("CSV has no headers.")
                return

            headers = reader.fieldnames
            rows = list(reader)

        incomplete_rows = 0
        duplicate_rows = 0
        seen = set()
        empty_columns = {header: 0 for header in headers}

        for row in rows:
            values = tuple(row.get(h, "") or "" for h in headers)

            if values in seen:
                duplicate_rows += 1
            else:
                seen.add(values)

            if any(not value.strip() for value in values):
                incomplete_rows += 1

            for header in headers:
                if not (row.get(header) or "").strip():
                    empty_columns[header] += 1

        print("\n--- CSV Quality Report ---")
        print(f"Total rows: {len(rows)}")
        print(f"Total columns: {len(headers)}")
        print(f"Incomplete rows: {incomplete_rows}")
        print(f"Duplicate rows: {duplicate_rows}")

        print("\nEmpty values per column:")

        for column, count in empty_columns.items():
            print(f"{column}: {count}")

        valid_rows = len(rows) - incomplete_rows

        print("\nComplete row percentage:")

        percentage = (
            valid_rows / len(rows) * 100
            if rows else 0
        )

        print(f"{percentage:.2f}%")

    except (OSError, csv.Error) as error:
        print(f"Error: {error}")

def main():
    filename = input("Enter CSV file path: ").strip()
    analyze_csv(filename)

if __name__ == "__main__":
    main()
