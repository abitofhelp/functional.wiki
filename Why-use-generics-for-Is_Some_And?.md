I used generic formal subprograms because access-to-subprogram types are prohibited in SPARK.  Functional is SPARK_Mode => On, so no function pointers.  I use static dispatching, as discussed in Question 1, which has no runtime overhead: zero indirection, zero function pointer, etc.  This aligns well with my goal for Desktop to safety-critical embedded systems.

### TRADE-OFFS
I asked Claude Code for a summary, and the following table shows a consise comparison:
Yes, you need an instantiation per predicate. But you get:

  | Concern  | Access-to-Subprogram | Generic Formal           |
  |----------|----------------------|--------------------------|
  | SPARK    | ❌ Prohibited        | ✅ Full support         |
  | Inlining | ❌ Indirect call     | ✅ Direct/inlined       |
  | Proof    | ❌ Unknown target    | ✅ Known at compile tie |
  | Overhead | Runtime indirection  | Zero                     |
  | Syntax   | Slightly simpler     | One-time instantiation   |

  The generic approach is the idiomatic Ada way for SPARK-compatible higher-order functions.