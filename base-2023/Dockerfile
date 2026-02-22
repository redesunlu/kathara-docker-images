FROM kathara/quagga
ARG DEBIAN_FRONTEND="noninteractive"
RUN apt update
RUN apt upgrade -y

RUN apt install -y \
	alpine \
	apache2 \
	dovecot-pop3d \
	exim4 \
	iptables \
	lynx \
	nmap \
	radvd \
	squid \
	telnetd \
	tshark \
	w3m \
	xinetd && \
	apt-get install -y --no-install-recommends python3-scapy && \
	rm -rf /var/lib/apt/lists/* && \
	apt clean && \
	rm -rf /tmp/* /var/lib/apt/lists/* /var/tmp/*

ENTRYPOINT ["bash"]
