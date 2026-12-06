# Compiler and flags
CC = $(CROSS_COMPILE)gcc
CFLAGS = -Wall -Wextra -g -MMD -MP
LIB_DIR = .

# Target executable and source files
TARGET = hello
SRCS = main.c
OBJS = $(SRCS:.c=.o)

# Shared Library
SH_LIB = message
LIB_TARGET = lib$(SH_LIB).so
SH_SRC = message.c
SH_OBJS = $(SH_SRC:.c=.o)
LDFLAGS = -L$(LIB_DIR) -Wl,-rpath,'$$ORIGIN'
LDLIBS = -l$(SH_LIB)

# Collect all generated .d dependency files
DEPS = $(SH_OBJS:.o=.d) $(OBJS:.o=.d)

# Default rule (runs when you type `make`)
all: $(TARGET)

# Link object files into the final executable
$(TARGET): $(LIB_TARGET) $(OBJS)
	$(CC) $(CFLAGS) $(LDFLAGS) -o $@ $(OBJS) $(LDLIBS)

#Link object files into the shared library
$(LIB_TARGET): $(SH_OBJS)
	$(CC) $(CFLAGS) -shared -o $@ $^

# Compile .c source files into .o object files
%.o: %.c
	$(CC) $(CFLAGS) -c -fPIC $< -o $@

-include $(DEPS)

# Remove compiled files
clean:
	rm -f $(TARGET) $(LIB_TARGET) $(OBJS) $(SH_OBJS) $(DEPS)

# Declare targets that do not generate files
.PHONY: all clean