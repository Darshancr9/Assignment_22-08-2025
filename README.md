1. Create a Dockerfile for a Custom Logging Container
	•	Inside the container:
	•	Install cron
	•	Create a cron job that writes the time to a log file every minute
	•	Mount a volume at /var/logs/ to persist logs
⸻

2. Set Up Nginx
	•	Mount a local HTML file (index.html) using a Docker volume
	•	Expose port 8080 and check that Nginx serves your content

⸻

3. Add Fluentd to Collect Logs
	•	Use fluent/fluentd image
	•	Configure it to:
	•	Read logs from the volume shared with your custom Alpine container
	•	Print those logs to stdout

⸻

4. Docker Networking
	•	Create a custom bridge network
	•	Connect all containers to it
	•	Ensure Nginx and Fluentd can talk to other containers via container names 

⸻


5. Logging Validation
	•	Check that your cron job logs are:
	•	Written to volume
	•	Picked up by Fluentd
	•	Printed to stdout

⸻

6. Clean Restart Test
	•	Stop and remove all containers
	•	Start again
	•	Ensure:
	•	Logs are still there (volume works)
	•	Cron restarts
	•	Nginx still serves HTML

⸻
7. Limit CPU and memory usage for each container
