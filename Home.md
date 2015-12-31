Welcome to the EFLogger wiki!

Notice:
1. With Fluent API, if you defined property that'll be used as foreign key, the ObjectStateManager can not log Relationship. But it can log for foreign key ID's change.
```
class A : Entity
{
    public int Id { get; set; }
    public string Name { get; set; }

    public virtual ICollection<B> Bs { get; set; }
}

class B : Entity
{
    public int Id { get; set; }
    public int? AId { get; set; }

    public virtual A { get; set; }
}
```
ObjectStateManager can not log if you define with `HasForeignKey` for property or use default ForeignKey property name like "AId".
```
modelBuilder.Entity<B>.HasOptional<A>(b => b.A).WithMany(a => a.Bs).HasForeignKey(b => b.AId);
// OR
modelBuilder.Entity<B>.HasOptional<A>(b => b.A).WithMany(a => a.Bs);
```

One case it gonna works is not define ForeignKey and set property name rather than default. But with this, the A1Id will not change because It's a normal property.
Look for [Conventions-Code-First](http://blogs.msdn.com/b/efdesign/archive/2010/06/01/conventions-for-code-first.aspx) to automatic ForeignKey property name infer.