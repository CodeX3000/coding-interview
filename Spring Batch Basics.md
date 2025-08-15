# Important Terms in Spring Batch

Spring Batch is a robust batch processing framework in the Spring ecosystem designed to handle large volumes of data and complex job executions. Below are some important terms and concepts in Spring Batch:

## 1. **Job**
A `Job` represents the entire batch process. It is composed of one or more `Step`s and is defined in a declarative or programmatic way.

## 2. **Step**
A `Step` is an independent phase of a job, containing all the logic needed to complete a stage in a batch process. Each step usually involves reading, processing, and writing data.

## 3. **JobLauncher**
`JobLauncher` is the interface used to launch a batch job. It triggers the execution of a job with specified parameters.

## 4. **JobRepository**
`JobRepository` is a central store that keeps metadata related to job executions such as job instances, executions, and step executions. It enables restart and tracking.

## 5. **JobInstance**
A `JobInstance` represents a unique job definition with a specific set of parameters. Multiple executions can belong to a single job instance.

## 6. **JobExecution**
A `JobExecution` represents a specific run of a job instance. It holds execution status, timestamps, and execution context.

## 7. **StepExecution**
A `StepExecution` tracks the execution of a single step within a job execution. It records status, counts (read, write, skip), and errors.

## 8. **ItemReader**
An `ItemReader` is used to read data from a data source. It acts as the input for a step.

## 9. **ItemProcessor**
An `ItemProcessor` processes or transforms data between reading and writing. It is optional but useful for filtering or modifying data.

## 10. **ItemWriter**
An `ItemWriter` writes the processed data to a destination, such as a database or file.

## 11. **ExecutionContext**
The `ExecutionContext` is a data structure used to store information that needs to be persisted between job or step executions, such as checkpoint information.

## 12. **JobParameters**
`JobParameters` are used to uniquely identify a job instance. They are passed when launching a job and can influence job behavior.

## 13. **Listeners**
Listeners provide hooks to execute custom logic before or after job/step/item execution. Examples include `JobExecutionListener`, `StepExecutionListener`, `ItemReadListener`, `ItemWriteListener`, etc.

## 14. **SkipPolicy**
Defines rules for skipping items in case of errors during processing or writing.

## 15. **RetryPolicy**
Specifies how many times Spring Batch should retry an operation if it fails.

## 16. **Partitioning**
Partitioning is a mechanism to split a step into multiple parallel executions for performance optimization.

## 17. **Chunk-Oriented Processing**
A common processing model in Spring Batch where data is read, processed, and written in chunks (e.g., 100 items at a time).

## 18. **Tasklet**
An alternative to chunk-based processing. A `Tasklet` is a simple interface for custom one-time logic in a step (e.g., file deletion, triggering an API call).

## 19. **Flow**
A `Flow` is a sequence of steps that can be reused and combined in jobs.

## 20. **JobBuilderFactory & StepBuilderFactory**
These are builder classes used to programmatically define jobs and steps in Spring Batch configuration.

---

## Sample Spring Batch Code - Reader, Processor, Writer (Chunk-Oriented)
```java
@Configuration
@EnableBatchProcessing
public class ChunkJobConfig {

    @Autowired
    private JobBuilderFactory jobBuilderFactory;

    @Autowired
    private StepBuilderFactory stepBuilderFactory;

    @Bean
    public Job chunkJob(JobCompletionNotificationListener listener, Step chunkStep) {
        return jobBuilderFactory.get("chunkJob")
                .incrementer(new RunIdIncrementer())
                .listener(listener)
                .flow(chunkStep)
                .end()
                .build();
    }

    @Bean
    public Step chunkStep(ItemReader<String> reader, ItemProcessor<String, String> processor, ItemWriter<String> writer) {
        return stepBuilderFactory.get("chunkStep")
                .<String, String>chunk(10)
                .reader(reader)
                .processor(processor)
                .writer(writer)
                .build();
    }

    @Bean
    public ItemReader<String> reader() {
        return new ListItemReader<>(List.of("One", "Two", "Three"));
    }

    @Bean
    public ItemProcessor<String, String> processor() {
        return item -> item.toUpperCase();
    }

    @Bean
    public ItemWriter<String> writer() {
        return items -> items.forEach(System.out::println);
    }

    @Bean
    public JobCompletionNotificationListener listener() {
        return new JobCompletionNotificationListener();
    }
}

public class JobCompletionNotificationListener extends JobExecutionListenerSupport {
    @Override
    public void afterJob(JobExecution jobExecution) {
        if (jobExecution.getStatus() == BatchStatus.COMPLETED) {
            System.out.println("Job finished successfully.");
        }
    }
}
```

## Sample Spring Batch Code - Tasklet Based Step
```java
@Configuration
@EnableBatchProcessing
public class TaskletJobConfig {

    @Autowired
    private JobBuilderFactory jobBuilderFactory;

    @Autowired
    private StepBuilderFactory stepBuilderFactory;

    @Bean
    public Job taskletJob() {
        return jobBuilderFactory.get("taskletJob")
                .start(taskletStep())
                .build();
    }

    @Bean
    public Step taskletStep() {
        return stepBuilderFactory.get("taskletStep")
                .tasklet(new Tasklet() {
                    @Override
                    public RepeatStatus execute(StepContribution contribution, ChunkContext chunkContext) throws Exception {
                        System.out.println("Executing Tasklet Step Logic");
                        return RepeatStatus.FINISHED;
                    }
                })
                .build();
    }
}
```


