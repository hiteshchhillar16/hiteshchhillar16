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

Forced means there is no other way to do it. Chosen means there was another way, so you can ask why this one was picked.

I write about what I'm learning at [hiteshchhillar16.github.io](https://hiteshchhillar16.github.io/).
