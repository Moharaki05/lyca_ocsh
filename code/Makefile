CC := cc
CFLAGS := -Wall -Wextra -Iinclude -O1 

SRCDIR := src
INCDIR := include
BINDIR := bin
BUILDDIR := build
DEPS := figlet cowsay
PREFIX_BIN := ~/bin
KERNEL := $(shell uname)


PROGRAM := $(BINDIR)/ocsh

SRCS := $(wildcard $(SRCDIR)/*.c)

OBJS := $(SRCS:.c=.o)

all: $(PROGRAM)

$(PROGRAM): $(OBJS) | $(BINDIR)
	$(CC) $(CFLAGS) $(OBJS) -o $(PROGRAM)

$(SRCDIR)/%.o: $(SRCDIR)/%.c
	$(CC) $(CFLAGS) -c $< -o $@

$(BINDIR):
	mkdir -m=755 -p $(BINDIR)

run: all
	PATH="$(CURDIR)/$(BINDIR):$$PATH" ./$(PROGRAM)

clean:
	@echo "(-) Removing ocsh object files.."
	rm -f $(SRCDIR)/*.o
	rm -f $(PROGRAM)

install:
	@echo "(+) Installing ocsh.."
	install -d -m 755 $(PREFIX_BIN)
	mv ./bin/ocsh $(PREFIX_BIN)

uninstall:
	@echo "(-) Uninstalling ocsh.."
	[[ -d $(PREFIX_BIN) ]] && rm -f $(PREFIX_BIN)/ocsh

check-cmd = $(shell command -v $(1) >/dev/null 2>&1 && echo 1 || echo 0)

APT := $(call check-cmd,apt)

DNF := $(call check-cmd,dnf)

PACMAN := $(call check-cmd,pacman)

BREW := $(call check-cmd,brew)


dep:
ifeq ($(APT),1)
	@echo "* Kernel: $(KERNEL)"
	@echo "Installing dependencies..."
	@sudo apt update
	@sudo apt install cowsay figlet -y
else ifeq ($(DNF),1)
	@echo "* Kernel: $(KERNEL)"
	@echo "Installing dependencies..."
	@sudo dnf update
	@sudo dnf in cowsay figlet -y
else ifeq ($(PACMAN),1)
	@echo "* Kernel: $(KERNEL)"
	@echo "Installing dependencies..."
	@sudo pacman -Syu
	@sudo pacman -S cowsay figlet
else ifeq ($(BREW),1)
	@echo "* Kernel: $(KERNEL)"
	@echo "Installing dependencies..."
	@brew update
	@brew install cowsay figlet
else
	@echo "* Kernel: $(KERNEL)"
	@echo "Your system  is not supported"
	@exit 1
endif



help:
	@echo "-- Available make options: --"
	@echo ""
	@echo "* default	 - Builds, Installs the deps and ocsh"
	@echo "* all	 	 - Builds ocsh (default build option)"
	@echo "* dep		 - Installs dependencies needed by ocsh"
	@echo "* install	 - Installs ocsh (in ~/bin)"
	@echo "* uninstall 	 - Uninstalls ocsh from ~/bin"
	@echo "* clean	 	 - Removes object files built by make"
	@echo "* help	 	 - Displays help message and usage targets for make"

default: all install dep

.PHONY: all run clean install uninstall help dep default

