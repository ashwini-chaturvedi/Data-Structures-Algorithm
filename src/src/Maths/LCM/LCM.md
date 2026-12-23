```java
private long gcd(long a, long b) {
        while (b != 0) {
            long temp = b;
            b = a % b;
            a = temp;
        }
        return a;
    }

    private long lcm(long a, long b, long limit) {
        long g = gcd(a, b);
        long x = a / g;

        if (x > limit / b) {
            return limit + 1;
        }

        return x * b;
    }
```
