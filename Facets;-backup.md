# FACETS:backUp

> - fit$cncf$cnlr.median - fit$dipLogR = GAIN/LOSS
> - lcn.em = NA segments. There can be clear focal amplifications i.e. large tcn.em but due to the sparsity of het SNPs we can't determine lcn unambiguously   
> - tcn = 1 automatically implies lcn = 0. So (1, NA) shouldn't occur (bug)   
> - Use snp.nbhd in preProcSample to space them wider for WGS (say 500) than for WES (250) and targeted panel (150)
> - mafR: summary statistics for logODDS (B-allele Frequency)
sqrt(mafR) is used in the plot (middle): Because we don't know if the reference allele is in the maternal or paternal chromosome the log-odds-ratio for any het SNP can be positive or negative. But the square of it has a constant mean in a segment. What we call mafR in the output is an estimate of squared log-odds-ratio. Hence square root in plotSample. I will add this to the documentation.    
> use this installation guide: https://bandla-chai.gitbook.io/facets-preview/installation2
