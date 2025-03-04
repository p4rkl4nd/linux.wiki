# [Honey Pot](https://en.wikipedia.org/wiki/Honeypot_(computing))

## Create a GCP VPC network

```sh
gcloud compute networks create vpc-honey-pot \
  --description="Fly trap" \
  --subnet-mode=auto \
  --mtu=1460 \
  --bgp-routing-mode=regional \
  --bgp-best-path-selection-mode=legacy
```

## Anti-Firewall Rule

```
gcloud compute firewall-rules create fwr-honey-pot-all \
  --network vpc-honey-pot \
  --allow tcp,udp,icmp \
  --source-ranges 0.0.0.0/0 
```

## Spin up vm
```sh
gcloud compute instances create gce-honey-pot \
  --project=parkland-csc271-sp2025 \
  --zone=us-central1-a \
  --machine-type=e2-micro \
  --network-interface=network-tier=PREMIUM,stack-type=IPV4_ONLY,subnet=vpc-honey-pot
```

## SSH into your new vm.
```sh
gcloud compute ssh gce-honey-pot
```

## Listen on port 3389 for 'whatever'.  *`tee` is used to 'split' STDOUT to both file and console STDOUT.*

```sh
testy@gce-honey-pot:~$ ncat -lk 3389 | tee 3389.txt
```

Look at `/etc/services` for a list of standard services and thier ports.  Setup more than one honeypot. What ports get the most traffic?  Can we assume that all traffic is malicious?


