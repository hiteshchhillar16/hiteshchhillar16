# Hitesh Chhillar

Lead AI security engineer at a medical device company.

AI can explain any file to you, and you can still be unable to question it. I build [agent skills](https://github.com/hiteshChhillar16/skills) to close that gap. The main one sorts each part of a design into two kinds:

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0
WORKDIR /src

# Chosen: copying the project file first keeps the restore cached when only code changes.
COPY app.csproj .
RUN dotnet restore

# Forced: publish cannot compile source that is not there yet.
COPY . .
RUN dotnet publish -c Release
```

If a part is forced, nothing else works, so learn it. If it was chosen, something else would have worked, so ask what the choice cost.

I compare the skills with the same model and no skill. [`explain`](https://github.com/hiteshChhillar16/skills/blob/main/skills/explain/SKILL.md) won on a file that was new to me, with me as the judge. [`walk-me-through`](https://github.com/hiteshChhillar16/skills/blob/main/skills/walk-me-through/SKILL.md) has not won yet. Eight of the twelve are still untested.
