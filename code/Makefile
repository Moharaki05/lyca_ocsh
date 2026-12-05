CC := cc
CFLAGS := -Wall -Wextra -Iinclude -O1 

SRCDIR := src
INCDIR := include
BINDIR := bin
BUILDDIR := build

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
	install -d -m 755 ~/bin
	mv ./bin/ocsh ~/bin

uninstall:
	@echo "(-) Uninstalling ocsh.."
	[[ -d ~/bin ]] && rm -f ~/bin/ocsh

help:
	@echo "-- Available make options: --"
	@echo ""
	@echo "* all	 	 - Builds ocsh (default build option)"
	@echo "* install	 - Installs ocsh (in ~/bin)"
	@echo "* uninstall 	 - Uninstalls ocsh from ~/bin"
	@echo "* clean	 	 - Removes object files built by make"
	@echo "* help	 	 - Displays help message and usage targets for make"


.PHONY: all run clean install uninstall help

