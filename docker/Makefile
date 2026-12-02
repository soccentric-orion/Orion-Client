IMAGE_NAME ?= orion-client

.PHONY: build run clean delete-images

build:
	@echo "Building Docker image $(IMAGE_NAME) for STM32MP157F (ARM64)..."
	docker buildx build --platform linux/arm64 --load --build-arg UID=$(shell id -u) --build-arg GID=$(shell id -g) -t $(IMAGE_NAME) .

run:
	# No --gpus flag: STM32MP157F has no CUDA-capable GPU
	docker run -it --rm --hostname "STM32MP157F" $(IMAGE_NAME)

clean:
	docker rmi $(IMAGE_NAME) || true

delete-images:
	docker rmi $(docker images -q) || true
