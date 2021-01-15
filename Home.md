# Automation Framework - Entity Framework
## Overview
This library provides some classes which simplify the implementation of Entity Framework with Automation Framework.
## `EFDataLayer`
Is a generic abstract class with the following constraints:
```c#
    public abstract class EFDataLayer<TDbContext, TJob, TRequest, TMetaData, TStage> : IDataLayer
        where TDbContext : DbContext
        where TJob : EFJob
        where TRequest : EFRequest
        where TMetaData : class, IMetaData
        where TStage : EFStage
```
It implements all of the `IDataLayer` interface and provides four much simpler methods to implement when inherited.
```c#
    public class DataLayer<TMetaData> 
        : EFDataLayer<Context, Job, Request, TMetaData, Stage> 
        where TMetaData : class, IMetaData
    {
        protected override Job CreateEntityFrameworkJob(IKernel kernel) =>
            new Job
            {
                Name = kernel.Name,
                Version = kernel.Version,
                CreatedAt = DateTime.Now,
            };

        protected override Request CreateEntityFrameworkRequest(IRunInfo runInfo, TMetaData metaData) =>
            new Request
            {
                JobId = GetRunInfo(runInfo).JobId,
                RunType = runInfo.Type,
                Path = runInfo.Path,
                MetaDataJson = metaData.ToJson(),
            };

        protected override Stage CreateEntityFrameworkStage(IModule module) =>
            new Stage
            {
                Name = module.Name,
                JobId = GetRunInfo(module.RunInfo).JobId,
                RequestId = GetRunInfo(module.RunInfo).RequestId,
                Path = module.StagePath,
                Status = StageStatuses.None,
                StartedAt = DateTime.Now,
            };

        protected override EFDbContextFactory GetDbContextFactory() => new DbContextFactory();
    }
```
## `EFJob`
There is no need to implement anything when inherited but it allows for adding to the table.
```c#
    public class Job : EFJob { }
```
## `EFRequest`
There is no need to implement anything when inherited but it allows for adding to the table.
```c#
    public class Request : EFRequest { }
```
## `EFStage`
There is no need to implement anything when inherited but it allows for adding to the table.
```c#
    public class Stage: EFStage { }
```
## `DbContext`
A `DbContext` class must be implemented for Entity Framework, below is an example implementation. For more information see the Entity Framework Core documentation.
```c#
    public class Context : DbContext
    {
        public DbSet<Job> Jobs { get; set; }
        public DbSet<Request> Requests { get; set; }
        public DbSet<Stage> Stages { get; set; }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            modelBuilder.Entity<Request>()
                .HasOne<Job>()
                .WithMany()
                .HasForeignKey(r => r.JobId);

            modelBuilder.Entity<Stage>()
                .HasOne<Request>()
                .WithMany()
                .HasForeignKey(r => r.RequestId);

            modelBuilder.Entity<Stage>()
                .HasOne<Job>()
                .WithMany()
                .HasForeignKey(r => r.JobId);

            modelBuilder.Entity<Stage>()
                .Property(e => e.Path)
                .HasConversion(
                    v => v.ToString(),
                    v => StagePath.Parse(v));

            modelBuilder.Entity<Request>()
                .Property(e => e.Path)
                .HasConversion(
                    v => v.ToString(),
                    v => StagePath.Parse(v));
        }
    }
```
## `EFDbContextFactory`
Is used to create instances of the DbContext.
```c#
    public class DbContextFactory : EFDbContextFactory
    {
        public override DbContext Create() =>
            new Context();
    }
```