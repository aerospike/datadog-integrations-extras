FROM ruby:latest@sha256:d5115d88dd8b35eaea515d02f12c29aba5d2c4db287016914201b2f008a76476

COPY script.sh /opt/local/script.sh

RUN chmod 755 /opt/local/script.sh

RUN gem install nats

CMD ["/opt/local/script.sh"]
