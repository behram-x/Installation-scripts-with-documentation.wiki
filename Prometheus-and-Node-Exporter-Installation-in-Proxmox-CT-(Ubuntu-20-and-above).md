**How To Install Prometheus & Node Exporter**

Update system

```
apt update
```

**Prometheus Installation**

**1.** First of all, let create a `dedicated Linux user` or sometimes called a system account for `Prometheus`. Having individual users for each service serves two main purposes:
- It is a security measure to reduce the impact in case of an incident with the service.
- It `simplifies administration` as it becomes easier to track down what resources belong to which service.

To create a system user or `system account`, run the following command:

```
useradd \
    --system \
    --no-create-home \
    --shell /bin/false prometheus
```


`--system` - Will create a system account.
`--no-create-home` - We don't need a home directory for Prometheus or any other system accounts in our case.
`--shell /bin/false` - It prevents logging in as a Prometheus user.
`prometheus` - Will create Prometheus user and a group with the exact same name.

**2.** check the latest version of Prometheus from the download page

```
https://prometheus.io/download/
```

**3.** You can use the `curl` or `wget` command to download Prometheus latest version just edit the version in the command.

```
wget https://github.com/prometheus/prometheus/releases/download/v2.32.1/prometheus-2.32.1.linux-amd64.tar.gz
```
**4.** Then, we need to extract all `Prometheus` files from the archive.

```
tar -xvf prometheus-2.32.1.linux-amd64.tar.gz
```
**5.** You need a folder for Prometheus `configuration files`.

```
sudo mkdir -p /etc/prometheus
```
**6.** Now, let's change the `directory` to Prometheus and move some files.

```
cd prometheus-2.32.1.linux-amd64
```
**7.** First of all, let's move the prometheus `binary` and a `promtool` to the `/usr/local/bin/`. promtool is used to check configuration files and Prometheus rules.

```
mv prometheus promtool /usr/local/bin/
```
**8.** Optionally, we can move `console libraries` to the Prometheus configuration `directory`. `Console templates `allow for the creation of arbitrary consoles using the `Go templating language`. You don't need to worry about it if you're just getting started.

```
sudo mv consoles/ console_libraries/ /etc/prometheus/
```
**9.** Finally, let's move the example of the main prometheus `configuration file`.

```
mv prometheus.yml /etc/prometheus/prometheus.yml
```
**10.** To avoid permission issues, you need to set correct ownership for the `/etc/prometheus/`

```
sudo chown -R prometheus:prometheus /etc/prometheus/
```
**11.** You can delete the archive and a Prometheus folder when you are done.

```
cd
rm -rf prometheus*
```
**12.** Verify that you can execute the Prometheus binary by running the following command:

```
prometheus --version
```

**13.** To get more information and configuration options, run Prometheus help.

```
prometheus --help
```
**14.** We're going to use some of these options in the `service` definition.
We're going to use systemd, which is a system and service manager for `Linux` operating systems. For that, we need to create a systemd `unit configuration file`.

```
nano /etc/systemd/system/prometheus.service
```
```
prometheus.service

[Unit]
Description=Prometheus
Wants=network-online.target
After=network-online.target

StartLimitIntervalSec=500
StartLimitBurst=5

[Service]
User=prometheus
Group=prometheus
Type=simple
Restart=on-failure
RestartSec=5s
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/etc/prometheus \
  --web.console.templates=/etc/prometheus/consoles \
  --web.console.libraries=/etc/prometheus/console_libraries \
  --web.listen-address=0.0.0.0:9090 \
  --web.enable-lifecycle

[Install]
WantedBy=multi-user.target
```

> Let's go over a few of the most important options related to systemd and Prometheus. Restart - Configures whether the service shall be restarted when the service process exits, is killed, or a timeout is reached.
> `RestartSec` - Configures the time to sleep before restarting a service.
> `User and Group` - Are Linux user and a group to start a Prometheus process.
> `--config.file=/etc/prometheus/prometheus.yml` - Path to the main Prometheus configuration file.
> `--storage.tsdb.path=/etc/prometheus` - Location to store Prometheus data.
> `--web.listen-address=0.0.0.0:9090` - Configure to listen on all network interfaces. In some situations, you may have a proxy such as nginx to redirect requests to Prometheus. In that case, you would configure Prometheus to listen only on localhost.
> `--web.enable-lifecycle --` Allows to manage Prometheus, for example, to reload configuration without restarting the service.



**16.** To automatically start the Prometheus after reboot, run `enable`.

```
systemctl enable prometheus
```

**17.** Then just start the Prometheus.

```
sudo systemctl start prometheus
```
**18.** To check the status of Prometheus run following command:

```
sudo systemctl status prometheus
```
**19.** Suppose you encounter any issues with Prometheus or are unable to start it. The easiest way to find the problem is to use the `journalctl` command and search for errors.

```
journalctl -u prometheus -f --no-pager
```
**20.** Now we can try to access it via browser. I'm going to be using the IP address of the Ubuntu server. You need to append port 9090 to the IP. For example http://<ip>:9090.
If you go to targets, you should see only one - Prometheus target. It scrapes itself every 15 seconds by default.

**Node Exporter Installation**

**1.** Next, we're going to set up and configure `Node Exporter` to collect Linux `system metrics` like `CPU load` and `disk I/O`. Node Exporter will expose these as Prometheus-style metrics. 
First, let's create a `system user` for Node Exporter by running the following command:

```
sudo useradd \
    --system \
    --no-create-home \
    --shell /bin/false node_exporter
```
**2.** You can download Node Exporter from the same page.

```
https://prometheus.io/download/
```
**3.** Use `wget` command to download binary.

```
wget https://github.com/prometheus/node_exporter/releases/download/v1.3.1/node_exporter-1.3.1.linux-amd64.tar.gz
```
**4.** Extract node exporter from the archive.


```
tar -xvf node_exporter-1.3.1.linux-amd64.tar.gz

```
**5.** Move binary to the `/usr/local/bin`.

```
sudo mv \
  node_exporter-1.3.1.linux-amd64/node_exporter \
  /usr/local/bin/
```

**6.** Clean up, delete node_exporter `archive` and a folder.

```
rm -rf node_exporter*
```

**7.** Verify that you can run the binary.


```
node_exporter --version

```

**8.** Node Exporter has a lot of plugins that we can enable. If you run Node Exporter help you will get all the options.

```
node_exporter --help

```
**9.**`--collector.logind` We're going to enable login controller, just for the demo.
Next, create similar `systemd` unit file.

```
nano /etc/systemd/system/node_exporter.service
```
```
node_exporter.service

[Unit]
Description=Node Exporter
Wants=network-online.target
After=network-online.target

StartLimitIntervalSec=500
StartLimitBurst=5

[Service]
User=node_exporter
Group=node_exporter
Type=simple
Restart=on-failure
RestartSec=5s
ExecStart=/usr/local/bin/node_exporter \
    --collector.logind

[Install]
WantedBy=multi-user.target

```

**10.** Replace Prometheus user and group to `node_exporter`, and update `ExecStart` command.
To automatically start the Node Exporter after reboot, enable the service.

```
sudo systemctl enable node_exporter
```

**11.** Then start the Node Exporter.

```
sudo systemctl start node_exporter
```
**12.** Check the status of Node Exporter with the following command:

```
sudo systemctl status node_exporter
```
**13.** If you have any issues, check logs with `journalctl`

```
journalctl -u node_exporter -f --no-pager
```

**14.** At this point, we have only a single target in our Prometheus. There are many different service discovery mechanisms built into Prometheus. For example, Prometheus can dynamically discover targets in `AWS`, `GCP`, and other clouds based on the labels. In the following tutorials, I'll give you a few examples of deploying Prometheus in a cloud-specific environment. For this tutorial, let's keep it simple and keep adding static targets. Also, I have a lesson on how to deploy and manage Prometheus in the Kubernetes cluster.

**15.** To create a static target, you need to add `job_name` with `static_configs`.

```
nano /etc/prometheus/prometheus.yml
```

**Reference** :

```
https://antonputra.com/monitoring/Install-prometheus-and-grafana-on-ubuntu/
```