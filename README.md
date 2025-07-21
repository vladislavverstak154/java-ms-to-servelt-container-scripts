#!/usr/bin/env bash
set -e

# ====== CONFIGURATION ======
BASE_URL="https://repo.example.com/repository/releases/com/example"  # <-- group base URL
YML_FILE="artifacts.yml"
OUTPUT_FILE="output.csv"

# Hardcoded libraries to check
LIB1="spring-boot-starter-web"
LIB2="commons-lang3"

# CSV Header
echo "executable_jar,${LIB1}_version,${LIB2}_version" > "$OUTPUT_FILE"

# ====== SCRIPT START ======
while IFS=":" read -r name version; do
  # Remove spaces
  name=$(echo "$name" | xargs)
  version=$(echo "$version" | xargs)

  # Skip empty or commented lines
  [[ -z "$name" || "$name" == \#* ]] && continue

  # Remove trailing "_version" and replace underscores with dashes
  artifact=$(echo "$name" | sed 's/_version$//' | tr '_' '-')

  # Construct JAR name and URL
  JAR_FILE="${artifact}-${version}.jar"
  URL="${BASE_URL}/${artifact}/${version}/${JAR_FILE}"

  echo "Downloading $JAR_FILE from $URL..."
  curl -s -o "$JAR_FILE" "$URL" || true

  if [[ ! -s "$JAR_FILE" ]]; then
    echo "${JAR_FILE},NOT FOUND,NOT FOUND" >> "$OUTPUT_FILE"
    continue
  fi

  # Extract BOOT-INF/lib library list
  LIB_LIST=$(unzip -l "$JAR_FILE" | grep "BOOT-INF/lib" | awk '{print $4}' | sed 's#.*/##')

  # Get versions
  LIB1_VER=$(echo "$LIB_LIST" | grep "$LIB1" | sed -E "s/.*${LIB1}-([0-9][^.]*)\.jar/\1/" | head -n1)
  LIB2_VER=$(echo "$LIB_LIST" | grep "$LIB2" | sed -E "s/.*${LIB2}-([0-9][^.]*)\.jar/\1/" | head -n1)

  [[ -z "$LIB1_VER" ]] && LIB1_VER="NOT FOUND"
  [[ -z "$LIB2_VER" ]] && LIB2_VER="NOT FOUND"

  echo "${JAR_FILE},${LIB1_VER},${LIB2_VER}" >> "$OUTPUT_FILE"
done < "$YML_FILE"

echo "Done. CSV saved to $OUTPUT_FILE"
