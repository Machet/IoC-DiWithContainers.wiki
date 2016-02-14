```C#
namespace DDD.Example
{
    public class Money
    {
        public decimal Amount { get; private set; }
        public string CurrencyCode { get; private set; }

        public Money(decimal amount, string currecyCode)
        {
            Amount = amount;
            CurrencyCode = currecyCode;
        }

        public override bool Equals(object obj)
        {
            return Equals(obj as Money);
        }

        public bool Equals(Money other)
        {
            if (ReferenceEquals(null, other))
            {
                return false;
            }

            if (ReferenceEquals(this, other))
            {
                return true;
            }

            return other.Amount == Amount && other.CurrencyCode == CurrencyCode;
        }

        public override int GetHashCode()
        {
            unchecked
            {
                return (Amount.GetHashCode() * 397) ^ (CurrencyCode != null ? CurrencyCode.GetHashCode() : 0);
            }
        }

        public static bool operator ==(Money left, Money right)
        {
            return Equals(left, right);
        }

        public static bool operator !=(Money left, Money right)
        {
            return !Equals(left, right);
        }

        public static Money operator +(Money left, Money right)
        {
            if (left.CurrencyCode == right.CurrencyCode)
            {
                throw new ArgumentException("Only Money of the same currency can be added");
            }

            return new Money(left.Amount + right.Amount, left.CurrencyCode);
        }

        public static Money operator -(Money left, Money right)
        {
            if (left.CurrencyCode == right.CurrencyCode)
            {
                throw new ArgumentException("Only Money of the same currency can be added");
            }

            return new Money(left.Amount - right.Amount, left.CurrencyCode);
        }
    }
}
```