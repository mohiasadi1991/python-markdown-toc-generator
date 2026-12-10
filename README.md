import re
import argparse
from pathlib import Path


def create_slug(text):
  text = text.lower().strip()
  text = re.sub(r"[^\w\s-]", "", text)
  text = re.sub(r"[\s]+", "-", text)
  return text.strip("-")


def extract_headings(content):
  headings = []

  for line in content.splitlines():
      match = re.match(r"^(#{1,6})\s+(.+?)\s*#*\s*$", line)

      if match:
          level = len(match.group(1))
          title = match.group(2).strip()

          if title:
              headings.append((level, title))

  return headings


def generate_toc(headings):
  lines = ["## Table of Contents", ""]

  used_slugs = {}

  for level, title in headings:
      base_slug = create_slug(title)
      count = used_slugs.get(base_slug, 0)
      used_slugs[base_slug] = count + 1

      slug = base_slug if count == 0 else f"{base_slug}-{count}"

      indent = "  " * (level - 1)
      lines.append(f"{indent}- [{title}](#{slug})")

  return "\n".join(lines)


def main():
  parser = argparse.ArgumentParser(
      description="Generate a table of contents for Markdown files."
  )

  parser.add_argument("input", help="Input Markdown file")
  parser.add_argument(
      "-o", "--output",
      help="Output file (default: input_toc.md)"
  )

  args = parser.parse_args()

  input_path = Path(args.input)

  if not input_path.is_file():
      print("Error: Input file not found.")
      return

  content = input_path.read_text(encoding="utf-8")
  headings = extract_headings(content)

  if not headings:
      print("No Markdown headings found.")
      return

  toc = generate_toc(headings)
  output_path = Path(args.output) if args.output else (
      input_path.parent / f"{input_path.stem}_toc.md"
  )

  output_path.write_text(toc + "\n", encoding="utf-8")

  print(f"Found {len(headings)} headings.")
  print(f"Table of contents saved to: {output_path}")


if __name__ == "__main__":
  main()
