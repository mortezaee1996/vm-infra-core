FROM alpine:latest

RUN apk add --no-cache chrony

COPY chrony.conf /etc/chrony/chrony.conf

CMD ["sh", "-c", "rm -f /run/chrony/chronyd.pid && exec chronyd -d -f /etc/chrony/chrony.conf"]
