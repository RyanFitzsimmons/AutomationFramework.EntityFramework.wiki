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
