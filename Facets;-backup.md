# FACETS:backUp

> - fit$cncf$cnlr.median - fit$dipLogR = GAIN/LOSS
> - lcn.em = NA segments. There can be clear focal amplifications i.e. large tcn.em but due to the sparsity of het SNPs we can't determine lcn unambiguously   
> - tcn = 1 automatically implies lcn = 0. So (1, NA) shouldn't occur (bug)   
> - Use snp.nbhd in preProcSample to space them wider for WGS (say 500) than for WES (250) and targeted panel (150)
> - mafR: summary statistics for logODDS (B-allele Frequency)