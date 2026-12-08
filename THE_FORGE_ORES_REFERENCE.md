# The Forge (Roblox) — Complete Ore & Trait Reference Documentation' in obj:
        return obj
    if isinstance(obj, dict):
        for v in obj.values():
            r = find_md(v)
            if r: return r
    if isinstance(obj, list):
        for v in obj:
            r = find_md(v)
            if r: return r
    return None

with open(transcript_path, 'r', encoding='utf-8') as f:
    for line in f:
        if 'Complete Ore & Trait Reference Documentation' in line:
            entry = json.loads(line)
            s = find_md(entry)
            if s:
                idx = s.find('# The Forge (Roblox)')
                md_text = s[idx:]
                break

out_path = r'C:\Users\PC\.gemini\antigravity\scratch\MoonSanctumBot\THE_FORGE_ORES_REFERENCE.md'
if md_text:
    with open(out_path, 'w', encoding='utf-8') as f:
        f.write(md_text)
    print('Wrote', len(md_text), 'chars to', out_path)
else:
    print('Not found')
"