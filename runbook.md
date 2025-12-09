# Runbook — Grafana + Prometheus + Node Exporter (Starter)

- Check Grafana:    sudo systemctl status grafana-server
- Check Prometheus: sudo systemctl status prometheus
- Check node_exporter:
    curl http://<NODE_IP>:9100/metrics | head
