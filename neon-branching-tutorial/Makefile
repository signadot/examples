.PHONY: build deploy clean setup-db-secret setup-neon-secret all

IMAGE_NAME := signadot/neon-demo-users:latest

build:
	docker build -t $(IMAGE_NAME) -f ./docker/users-service.Dockerfile ./pkg/users-service

deploy:
	kubectl apply -f ./k8s

clean:
	kubectl delete -f ./k8s --ignore-not-found

# Neon API key for the neon-branch resource plugin, in the namespace its runner
# uses. Reads NEON_API_KEY from the environment, or asks for it.
setup-neon-secret:
	@echo "Creating Neon API credentials secret in signadot namespace..."
	@if [ -z "$$NEON_API_KEY" ]; then read -p "Enter your Neon API key: " NEON_API_KEY; fi; \
	kubectl create secret generic neon-api-credentials \
		--namespace=signadot \
		--from-literal=NEON_API_KEY="$$NEON_API_KEY" \
		--dry-run=client -o yaml | kubectl apply -f -

# Connection string of the Neon main branch, for the baseline users-service.
# Reads DATABASE_URL from the environment, or asks for it.
setup-db-secret:
	@echo "Creating database credentials secret..."
	@if [ -z "$$DATABASE_URL" ]; then read -p "Enter your Neon connection string: " DATABASE_URL; fi; \
	kubectl create secret generic users-db-credentials \
		--from-literal=DATABASE_URL="$$DATABASE_URL" \
		--dry-run=client -o yaml | kubectl apply -f -

all: build deploy
