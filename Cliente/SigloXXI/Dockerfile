FROM mono:6.12 AS build

WORKDIR /src

COPY SigloXXI.sln ./
COPY SigloXXI/ ./SigloXXI/
COPY SigloXXI.Data/ ./SigloXXI.Data/

RUN nuget restore SigloXXI/packages.config -PackagesDirectory packages && \
    nuget restore SigloXXI.Data/packages.config -PackagesDirectory packages

RUN msbuild SigloXXI/SigloXXI.csproj /p:Configuration=Release /p:TargetFrameworkVersion=v4.7.2 && \
    cp packages/Microsoft.AspNet.WebPages.*/lib/net45/*.dll SigloXXI/bin/

FROM mono:6.12-slim

RUN sed -i 's|http://deb.debian.org/debian|http://archive.debian.org/debian|g; s|http://deb.debian.org/debian-security|http://archive.debian.org/debian-security|g; /buster-updates/d' /etc/apt/sources.list && \
    apt-get -o Acquire::Check-Valid-Until=false update && \
    apt-get install -y --no-install-recommends mono-xsp4 && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY --from=build /src/SigloXXI/ /app/

EXPOSE 8080

CMD ["xsp4", "--port=8080", "--address=0.0.0.0", "--nonstop"]
