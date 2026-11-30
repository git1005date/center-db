# Keeps the desktop app's updates folder in step with its latest GitHub release, every 5 minutes.
# compose.yaml mounts the same volume read-only into the app, whose nginx serves it at /updates/.
FROM alpine:3.22
RUN apk add --no-cache curl jq
COPY sync-filing-updates /usr/local/bin/sync-filing-updates
RUN chmod 755 /usr/local/bin/sync-filing-updates
CMD ["/bin/sh", "-c", "while :; do sync-filing-updates /updates; sleep 300; done"]
