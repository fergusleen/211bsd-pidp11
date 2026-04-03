PROG=pidpdemo
CC=cc
CFLAGS=-O
CPPFLAGS=
LDFLAGS=
LDLIBS=

PREFIX=/home/user/pidpdemo
OBJS=src/main.o src/menu.o src/pager.o src/actions.o

.PHONY: all clean install

all: $(PROG)

$(PROG): $(OBJS)
	$(CC) $(CFLAGS) $(CPPFLAGS) -o $(PROG) $(OBJS) $(LDFLAGS) $(LDLIBS)

src/main.o: src/main.c src/menu.h src/actions.h src/compat.h
	$(CC) $(CFLAGS) $(CPPFLAGS) -c src/main.c -o src/main.o

src/menu.o: src/menu.c src/menu.h src/actions.h src/compat.h
	$(CC) $(CFLAGS) $(CPPFLAGS) -c src/menu.c -o src/menu.o

src/pager.o: src/pager.c src/pager.h src/menu.h src/compat.h
	$(CC) $(CFLAGS) $(CPPFLAGS) -c src/pager.c -o src/pager.o

src/actions.o: src/actions.c src/actions.h src/pager.h src/menu.h src/compat.h
	$(CC) $(CFLAGS) $(CPPFLAGS) -c src/actions.c -o src/actions.o

clean:
	rm -f $(PROG) $(OBJS)

install: $(PROG)
	test -d $(PREFIX) || mkdir $(PREFIX)
	test -d $(PREFIX)/pages || mkdir $(PREFIX)/pages
	test -d $(PREFIX)/scripts || mkdir $(PREFIX)/scripts
	cp $(PROG) $(PREFIX)/$(PROG)
	cp pages/*.txt $(PREFIX)/pages/
	cp scripts/sysinfo.sh $(PREFIX)/scripts/
