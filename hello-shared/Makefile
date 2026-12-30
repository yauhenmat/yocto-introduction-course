CROSS_COMPILE ?= aarch64-linux-
CC = $(CROSS_COMPILE)gcc

CPPFLAGS ?=
CFLAGS ?= -Wall -Wextra -O2
LDFLAGS ?=
LDLIBS ?=

.PHONY: all clean

all: hello libmessage.so

message.o: message.c message.h
	$(CC) $(CPPFLAGS) $(CFLAGS) -fPIC -c -o $@ $<

libmessage.so: message.o
	$(CC) $(LDFLAGS) -shared -o $@ $^

main.o: main.c message.h
	$(CC) $(CPPFLAGS) $(CFLAGS) -c -o $@ $<

hello: main.o libmessage.so
	$(CC) $(LDFLAGS) -o $@ main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN' $(LDLIBS)

clean:
	rm -f hello libmessage.so main.o message.o