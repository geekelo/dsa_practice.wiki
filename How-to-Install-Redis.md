# Update your package list
sudo apt update

# Install Redis
sudo apt install redis-server

# Start and enable Redis
sudo systemctl start redis-server
sudo systemctl enable redis-server

# Verify the Redis installation
sudo systemctl status redis-server

# Test Redis using the Redis CLI
redis-cli
# Once in the Redis CLI, run the following command to test:
# PING
