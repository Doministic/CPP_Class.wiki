# Syntax standards from the C++14 with C-Style

## Variables and instantiation
### Booleans (Bool)
// Booleans
bool b = true;
bool f;

### Characters (Char)
// Characters
char c = 'A';
char ch;

signed char sc = -1; // signed char
signed char sch; 

unsigned char uc = 255; // unsigned char
unsigned char uch;

### Integers (Ints, Short, Long)
// Integers
short s = -123;
short sh;

unsigned u = 42u; // unsigned int
int u;

int i = 42;
int in;

long l = 42L;
long lo;

long long ll = 42LL;
long long llo;

std::size_t n = 0; // Creating our own variable with our own size
std::size_t un;

### Precision Point Numbers (Floats, Double)
// Floating point
float f = 3.14f;
float fl;

double d = 2.71828;
double do;

long double ld = 1.0L;
long double ldo;

### Literals
// Literals (C++14 additions still allowed here)
int million = 1'000'000;     // digit separators
unsigned mask = 0b1010'1100; // binary literal - shows the actual 8-bit binary

### Pointers and References
// Pointers & references
int x = 7;
int* p = &x;
int& r = x; // references cannot be uninitialized.
const int& cr = x;
int* pnull = nullptr; // setting a pointer to nothing

### Strings
// Strings
const char* cstr = "hello"; 
std::string s1 = "hello std::string"; // uses a include when using std::string

### Containers
// STL containers
std::vector<int> v = {1,2,3}; 
std::map<std::string,int> m = {{"a",1},{"b",2}};
std::unordered_map<std::string,int> um = {{"x",24},{"y",25}};

// Pairs and tuples
std::pair<int,std::string> pr = {42, "answer"};
std::tuple<int,double,std::string> tp = {1, 2.0, "three"};

// Enums
enum class Mode : std::uint8_t { Read, Write, Append };  // creating the Enum
Mode mode = Mode::Read;  // using the enum

### Objects
// User-defined struct/class
struct Point { int x; int y; };  // creating the struct
Point pt = {10, 20};  // using the struct

class Box {  // creating a class (object) called box
public:  // variables that are accessible outside of the class
  Box(int w) : w(w) {}  // instantiation of the class (creating the box object)
  int width() const { return w; }  // creating a function called width that returns an integer
private:  // variables that are not accessible outside of the class 
  int w;  // an uninitialized variable called w
};
Box bx = Box(8);  // using the class and saving the object box into memory